# Mooncake 0.3.14：SSD offload + HA OpLog 下 P/D 重启启动失败问题总结

- 日期：2026-11-15
- 版本：Mooncake v0.3.14（commit `e1ea5d31`，Bump version to 0.3.14）
- 场景：Ascend NPU + vLLM-Ascend，Prefill/Decode 分离部署（TP=2、DP=1），Kubernetes
- 组件：
  - Mooncake Store HA：2 个 master Pod + 3 个 etcd（etcd 3.5.35）
  - SSD offload 开启（`enable_ssd_offload=true`）
  - master `enable_oplog=true`，`enable_oplog_snapshot=true`
- 已知触发条件：SSD 中保存的 KV 元数据足够多（约 1 万 key 量级），且 P/D 重启时重新注册 SSD cache

---

## 1. 核心结论

开启 SSD offload 且 master 开启 HA OpLog 后，当 client 本地 SSD 中缓存的对象足够多时，Prefill/Decode 重启会走以下路径：

```text
FileStorage::Init
  -> ScanMeta
  -> 对 SSD 中每个 KV 对象调用 NotifyOffloadSuccess
  -> master AddReplica / OpLog Reserve
```

大规模 ScanMeta 会在短时间内产生大量 OpLog entry，可能触发以下问题：

1. **OpLog batch 编码后超过 etcd 请求大小限制**
   - 超过 etcd server `--max-request-bytes`
   - 或超过 v0.3.14 etcd Go client 默认 `MaxCallSendMsgSize=2MiB`
2. **OpLog 在途窗口被填满**
   - `TASK_PENDING_LIMIT_EXCEEDED (-1401)`
3. **客户端把 ScanMeta 的第一个失败当成致命错误**
   - 不做重试，直接 `file storage init failed`
   - vLLM 报 `Initialize mooncake failed`

更严重的是 v0.3.14 的 leader OpLog writer 在遇到 `ETCD_OPERATION_ERROR` 时会**无限重试**，不会自动 terminal/退出，导致 master 表面仍是 leader，但所有元数据写入返回 `-1010`，必须手动重启 master / 倒换才能恢复。

---

## 2. 实际观察到的三种失败形态

### 2.1 etcd server 侧：`request is too large`

配置：

```text
master --oplog_batch_max_entries=8192
etcd --max-request-bytes 未设置（默认 1,572,864 / 1.5 MiB）
```

现象：

```text
etcdserver: request is too large
E... etcd_helper.cpp:280] TxnCompareAndPut failed: etcdserver: request is too large
```

实测 batch：

```text
8192 entries -> 约 1,474,595 bytes
```

加上 txn key、durable_prefix compare/put、protobuf/gRPC 开销后超过 etcd 默认 1.5 MiB。

随后：

```text
ETCD_OPERATION_ERROR (-1000)
```

### 2.2 etcd client 侧：`ResourceExhausted`

即使 etcd server 已调到 4 MiB，v0.3.14 的 etcd Go client 仍有内置 **2 MiB `MaxCallSendMsgSize`**，且没有 `--etcd_max_send_message_bytes` 参数。

现象：

```text
rpc error: code = ResourceExhausted
trying to send message larger than max (3026189 vs. 2097152)
E... etcd_helper.cpp:280] TxnCompareAndPut failed
```

实测：

```text
3,026,189 bytes ≈ 2.89 MiB
client 上限 2,097,152 bytes = 2 MiB
```

此时 master writer：

```text
ha_writer_accepting 0
ha_writer_last_error -1000
ha_writer_retry_count 持续增长
ha_writer_durable_batch 卡住
ha_writer_stuck_range 661509-669149
```

### 2.3 OpLog 在途窗口：`TASK_PENDING_LIMIT_EXCEEDED (-1401)`

即使 batch 字节没有超过 etcd 限制，大量 ScanMeta 仍可能把 `open_waiting_slots` 打满：

```text
E... file_storage.cpp:195] Failed to add object to master: TASK_PENDING_LIMIT_EXCEEDED
E... storage_backend.cpp:3714] Key iterator failed, error : TASK_PENDING_LIMIT_EXCEEDED
E... storage_backend.cpp:2390] Failed to add all object to master: TASK_PENDING_LIMIT_EXCEEDED
E... file_storage.cpp:208] Failed to scan meta and send to master: TASK_PENDING_LIMIT_EXCEEDED
E... real_client.cpp:1622] file storage init failed with error: TASK_PENDING_LIMIT_EXCEEDED
Worker ERROR: Initialize mooncake failed. ret=-1401
```

Master 侧：

```text
E... master_service.cpp:8580] Failed to add replica:
error=TASK_PENDING_LIMIT_EXCEEDED, key=Qwen3-30B-A3B...
```

典型场景：

- master `--oplog_batch_max_entries=4096`
- client `MOONCAKE_OFFLOAD_SCANMETA_ITERATOR_KEYS_LIMIT=512`
- Decode 2 个 rank 同时 ScanMeta
- master 已成功注册约 10,558 个 key，最后某个 chunk 撞窗口
- 客户端不重试，整个 Init 失败

这说明 **512 只是单 chunk 大小，不是总在途/速率控制**。多个 rank 连续发送 chunk 时，OpLog backlog 仍可累计到 4096。

---

## 3. 关键机制与参数关系

### 3.1 一个 KV 对象 = 一条 OpLog entry

ScanMeta 重注册时，每个 key 对应一条 `PUT_END` OpLog entry；失败清理时对应 `REMOVE`。

entry 结构大致为：

```text
[op_type, tenant_id, object_key, base64(payload)]
```

实测（Qwen3-30B 场景）：

```text
PUT_END: avg_key=160 B, avg_payload=160 B -> ~396 B/entry（含 JSON/base64 开销）
REMOVE : avg_key=160 B, avg_payload=0   -> ~180 B/entry
```

所以 batch 字节数主要由：

- key 字符串长度（模型名、并行配置、cache role/family、hash）
- payload 中的 replica descriptor 数量/类型
- op 类型组成（PUT_END 还是 REMOVE）
- base64/JSON 膨胀

决定，**不是由 KV tensor 数据大小直接决定**。模型 KV 大小只通过对象数量、key 长度、replica 元数据间接影响。

### 3.2 `oplog_batch_max_entries` 不是固定最大 4096

安全上限由以下约束共同决定：

```text
batch 编码字节 < min(
    etcd client MaxCallSendMsgSize,
    etcd server --max-request-bytes
)
```

当前约 396 B/entry：

- etcd client 2 MiB：理论上限约 5,000 entries
- etcd server 1.5 MiB：理论上限约 3,900 entries
- etcd server 4 MiB：server 侧放宽，但 client 2 MiB 仍是硬限制

因此 v0.3.14 下：

```text
oplog_batch_max_entries=2048  较安全
oplog_batch_max_entries=4096  接近上限，payload 变大仍可能失败
oplog_batch_max_entries=8192  实测会触发 request too large / ResourceExhausted
```

### 3.3 ScanMeta limit 是 rank 粒度，不是 P/D 实例共享配额

`MOONCAKE_OFFLOAD_SCANMETA_ITERATOR_KEYS_LIMIT` 由每个 client 的 `FileStorageConfig` 读取，每个 vLLM Worker/TP rank 独立生效。

但：

- master 的 `oplog_batch_max_entries` 是**所有 client 共享**的 OpLog 窗口
- 多个 rank 同时 ScanMeta 时，聚合突发 ≈ `并发 rank 数 × scan limit`
- 例如 4 ranks × 512 = 2,048；4 ranks × 1024 = 4,096
- 因此判断风险要看聚合突发，而不是单实例的 scan limit

---

## 4. v0.3.14 的软件缺陷/限制

1. **etcd client 2 MiB 发送限制不可配置**
   - v0.3.14 没有 `--etcd_max_send_message_bytes`
   - PR #5292 在 v0.3.14 之后才加入该能力
   - 即使 etcd server 调到 4 MiB，client 仍可能本地拒绝 2 MiB 以上请求

2. **`request is too large` / `ResourceExhausted` 被当作可重试错误**
   - `etcd_helper.cpp` 统一映射为 `ETCD_OPERATION_ERROR`
   - `OrderedOpLogWriter::IsRetryableWriteError()` 把 `ETCD_OPERATION_ERROR` 视为可重试
   - 同一个超大 batch 永远不可能成功，但 writer 会一直重试

3. **leader OpLog writer 的 retry timeout 没有接线**
   - `OrderedOpLogWriterConfig::retry_timeout` 默认 `0`
   - `MasterService` 创建 writer 时未设置
   - `--batch_oplog_retry_timeout_sec` 只被 standby/HotStandbyService 使用
   - 结果：无限重试，不进入 terminal，不触发 supervisor fail-stop

4. **客户端 ScanMeta 遇到 `-1401` 不重试**
   - 任一 key/批失败直接终止整个 `ScanMeta`
   - 导致接近完成的注册也全部作废

5. **OpLog 缺少字节级上限**
   - `ReserveBatch` 只检查 entry 数量，不检查编码后字节数

### 相关 upstream

- PR #3204（已合并）：增加 writer terminal state，但明确说明 `retry_timeout` 默认 0，无限重试行为不变；supervisor fail-stop 等为后续工作。
- PR #5053（open）：建议把 etcd request-too-large 识别为非重试，并对 batch 编码大小做上限检查。
- PR #5292（v0.3.14 之后合并）：使 HA etcd client 发送上限可配置（`--etcd_max_send_message_bytes`）。
- PR #3492（closed，未合并）：对 stale-handle cleanup 的 -1401/-1010 做有限重试，只缓解清理路径，不解决 writer 无限重试。
- 已提交 issue：<https://github.com/kvcache-ai/Mooncake/issues/5519>

---

## 5. 恢复/规避方案

### 5.1 立即恢复

1. 先降低 master：

```text
--oplog_batch_max_entries=2048
```

如果 etcd 已配置 4 MiB，4096 也可用，但要确认 batch 编码字节 < client 2 MiB，并保留余量。

2. 重启 master（writer 卡死无法自愈）：

```bash
kubectl -n mooncake-ha delete pod mooncake-master-0 mooncake-master-1
```

3. 降低客户端 ScanMeta chunk：

```bash
export MOONCAKE_OFFLOAD_SCANMETA_ITERATOR_KEYS_LIMIT=64
```

或 128，先单独启动 Decode，确认成功后再启动 Prefill。

4. 确认 worker 进程实际拥有该环境变量；仅设置 API server 环境不一定保证 worker 继承。

### 5.2 更稳的配置建议

- `oplog_batch_max_entries=2048`
- `MOONCAKE_OFFLOAD_SCANMETA_ITERATOR_KEYS_LIMIT=64~512`（根据 key 数量/并发 rank 实测）
- etcd `--max-request-bytes=4194304`（已配置）
- P/D 避免同时重启，最好错开
- 监控：
  - `ha_writer_accepting`
  - `ha_writer_last_error`
  - `ha_writer_retry_count`
  - `ha_writer_waiting_slots`
  - `ha_writer_committed_queue_depth`
  - `ha_writer_stuck_first/last_sequence`
  - master 日志中的 `request is too large` / `ResourceExhausted` / `TASK_PENDING_LIMIT_EXCEEDED`

### 5.3 长期修复

- 升级/回移 PR #5292：允许配置 etcd client 发送上限
  - 例如 `--etcd_max_send_message_bytes=8388608`
- 回移/参考 PR #5053：
  - request-too-large 非重试
  - 增加 batch 编码字节上限
- 给 ScanMeta 增加 `-1401` 重试/backoff
- 或者实现字节级 batch 上限 + 分批重注册，而不是仅按 entry 数
- 如果仍保留大 SSD cache，建议把 `oplog_batch_max_entries`、etcd client/server 上限、ScanMeta chunk 三者联合调优

### 5.4 不推荐的做法

- 不要仅把 `oplog_batch_max_entries` 调到 8192 而不改 client 发送上限：8192 × ~396 B ≈ 3.2 MB，会超过 client 2 MiB。
- 不要只改 etcd server `--max-request-bytes` 而不改 client 发送上限：当前多次失败就是 client 侧 2 MiB 导致。
- 不要在 master/client 运行中直接删除 etcd `/oplog/...` 的 durable_prefix/producer_view/batch key；会破坏 HA 恢复和 standby promotion。
- 不要删除正在运行 client 的 `.mooncake_local_disk.lock`。

---

## 6. 关键日志/指标速查

### master writer 卡死

```text
ha_writer_accepting 0
ha_writer_last_error -1000
ha_writer_retry_count 持续增长
ha_writer_waiting_slots > 0
ha_writer_stuck_first_sequence / last_sequence 非 0
```

日志：

```text
etcdserver: request is too large
ResourceExhausted: trying to send message larger than max (... vs. 2097152)
ETCD_OPERATION_ERROR (-1000)
UNAVAILABLE_IN_CURRENT_STATUS (-1010)
```

### OpLog 窗口背压

```text
TASK_PENDING_LIMIT_EXCEEDED (-1401)
Failed to add replica: error=TASK_PENDING_LIMIT_EXCEEDED
file storage init failed with error: TASK_PENDING_LIMIT_EXCEEDED
Initialize mooncake failed. ret=-1401
```

### 正常/异常判断

- `ha_writer_accepting=1`、`last_error=0`、`retry_count=0`：writer 健康
- `-1401`：流控/窗口问题，writer 可能仍健康，但客户端不会重试
- `-1000` + `ResourceExhausted` / `request too large`：writer 可能进入无限重试，必须重启/倒换
- `-1010`：当前 HA writer 不可用的下游表现

---

## 7. 补充案例：DSV4.1 TP8 启动失败（scanmeta limit 太小，确定性失败）

- 场景：`/workspace/tp8dsv41_mix.sh`，DSV4.1 TP8/EP8，8 个 rank
  - `MOONCAKE_CONFIG_PATH=/workspace/mooncake.json`
  - `ssd_offload_path=/data1/mooncakenvme`
  - 目录对应 `rank_0` ... `rank_7`（每个 rank 独立目录）
- 失败配置：
  ```bash
  MOONCAKE_OFFLOAD_SCANMETA_ITERATOR_KEYS_LIMIT=486
  ```
- bucket keys limit 使用默认值：`MOONCAKE_OFFLOAD_BUCKET_KEYS_LIMIT=500`
- 日志：
  ```text
  E... storage_backend.cpp:2406] Bucket key count exceeds limit:
  bucket_id=7351289140508, current_size=500, limit=486
  E... storage_backend.cpp:3708] Bucket scan failed, error : KEYS_EXCEED_BUCKET_LIMIT
  E... storage_backend.cpp:2390] Failed to add all object to master: KEYS_EXCEED_BUCKET_LIMIT
  E... file_storage.cpp:208] Failed to scan meta and send to master: KEYS_EXCEED_BUCKET_LIMIT
  E... real_client.cpp:1622] file storage init failed with error: KEYS_EXCEED_BUCKET_LIMIT
  RuntimeError: Initialize mooncake failed.
  ```
- 原因：
  - `BucketStorageBackend::BucketScan()` 会检查单个 bucket 的 key 数：
    ```cpp
    if (bucket_it->second->keys.size() > limit) {
        return ErrorCode::KEYS_EXCEED_BUCKET_LIMIT;
    }
    ```
  - 当前 bucket 里已有 500 个 key，而 scan limit 只有 486 → 500 > 486，ScanMeta 直接失败。
  - 这个失败与 master OpLog writer、etcd 请求大小无关；此时 master writer 健康、key=0。
- 性质：**确定性失败**，不是概率性问题。只要 bucket key 数大于 scan limit，就会必现。
- 约束：
  ```text
  MOONCAKE_OFFLOAD_SCANMETA_ITERATOR_KEYS_LIMIT
      >= MOONCAKE_OFFLOAD_BUCKET_KEYS_LIMIT
  ```
  默认 bucket keys limit 是 500，所以 scan limit 不能设 486，建议至少 512 或 1024。如果自定义了 bucket keys limit=N，则 scan limit 必须 >= N。
- 这个案例也说明：
  - `MOONCAKE_OFFLOAD_SCANMETA_ITERATOR_KEYS_LIMIT` 不能为了规避 OpLog 背压而无限制调小；它有硬下限。
  - 为了兼顾 OpLog 窗口和 bucket 约束，推荐 scan limit >= 512（或 >= 自定义 bucket_keys_limit），再通过错峰启动、重试/退避或升级来处理 -1401。
- TP8 额外风险：
  - DSV4.1 是 8 个 rank，8 × 512 = 4096，正好等于 master `oplog_batch_max_entries=4096`，聚合突发没有余量。
  - 因此把 486 改成 512 能解决 `KEYS_EXCEED_BUCKET_LIMIT`，但仍可能在某些时序下触发 `TASK_PENDING_LIMIT_EXCEEDED (-1401)`。
  - 更稳的方向：
    - 升级/回移 #5292，提高 etcd client 发送上限后，把 master OpLog 窗口调到 8192/12288；
    - 或给 ScanMeta 增加 -1401 重试/退避；
    - 或在可清缓存的前提下，把 `MOONCAKE_OFFLOAD_BUCKET_KEYS_LIMIT` 与 scan limit 一起降到 256 左右，让 8 个 rank 的聚合突发降到 2048。
  - 注意：仅修改 `MOONCAKE_OFFLOAD_BUCKET_KEYS_LIMIT` 不会改变已有 bucket 的 key 数；已有 bucket 仍是 500 key 时，scan limit 仍必须 >= 500。

## 8. 一句话总结

**Mooncake 0.3.14 在“SSD offload + HA OpLog”组合下，P/D 重启会把大量 SSD KV 元数据通过 ScanMeta 批量注册到 master。这里有两类不同故障：**

1. **确定性配置错误**：`MOONCAKE_OFFLOAD_SCANMETA_ITERATOR_KEYS_LIMIT` 小于 `MOONCAKE_OFFLOAD_BUCKET_KEYS_LIMIT` 时，单 bucket 的 key 数超过 scan limit，直接 `KEYS_EXCEED_BUCKET_LIMIT`，与 OpLog/etcd 无关。
2. **概率性背压/超限**：scan limit 设置合理但数据量大、多个 rank 并发 ScanMeta 时，可能把 master OpLog 窗口打满（-1401），或编码 batch 超过 etcd client/server 请求上限（ResourceExhausted / request-too-large）。v0.3.14 的 OpLog writer 还会对部分永久错误无限重试、不自动退出。

因此：scan limit 必须不小于 bucket keys limit（默认 500，建议 512/1024），同时要结合 `oplog_batch_max_entries`、etcd client/server 上限、P/D 错峰启动和重试/退避一起调优；否则 P/D 重启可能启动失败，master 也可能进入不可自愈状态，必须人工调参并重启/倒换。
