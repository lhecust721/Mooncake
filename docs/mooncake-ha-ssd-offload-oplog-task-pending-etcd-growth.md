# [Mooncake 0.3.14] HA + SSD Offload: master failover triggers TASK_PENDING_LIMIT_EXCEEDED and unbounded etcd MVCC growth

- **Status**: Open
- **Severity**: P1 — HA unavailable; etcd OOM/quota; prolonged KV lookup/get outage
- **Affected components**: `mooncake-master` HA (etcd backend, oplog), vLLM `FileStorage` SSD offload / metadata re-registration
- **Version**: Mooncake 0.3.14 (git `e1ea5d31`), image `vllm-ascend-mooncake-etcd:v0.30.0`; etcd v3.5.35
- **Deployment**: Kubernetes namespaces `mooncake-ha` (etcd + master) and `mooncake-vllm` (vLLM)
- **Key config**: `--enable_ha=true --enable_oplog=true --enable_oplog_snapshot=true --enable_offload=true`; etcd `--quota-backend-bytes=2GiB`, etcd memory limit `2Gi`; vLLM `enable_ssd_offload=true`
- **Keywords**: `TASK_PENDING_LIMIT_EXCEEDED`, oplog, `etcd_mvcc_db_total_size_in_use`, `SEGMENT_NOT_FOUND`, `NotifyOffloadSuccess`, `ReRegisterOffloadedObjects`, SSD offload, master failover, etcd lease

## Summary (English)

When Mooncake master HA is enabled together with vLLM SSD offload and `enable_oplog=true`, a master restart or active/standby failover can leave the cluster unable to recover if the SSD holds a large number of objects.

After the master becomes unavailable, vLLM `FileStorage` receives `SEGMENT_NOT_FOUND` from `OffloadObjectHeartbeat`, re-mounts its `LOCAL_DISK` segment and triggers `ReRegisterOffloadedObjects`, which scans the whole local SSD and reports object metadata to the master via `NotifyOffloadSuccess` in ~20,000-key batches.

For every key, the master appends a `PUT_END` oplog entry through `OrderedOpLogWriter`. The writer has a hard admission limit of `max_entries_per_batch = --oplog_batch_max_entries` (4096 in this deployment). A 20,000-key `NotifyOffloadSuccess` batch saturates the writer immediately; `AddReplica` fails with `TASK_PENDING_LIMIT_EXCEEDED` (master_service.cpp:8580). The client treats the batch as failed, aborts the scan and retries the same bucket every 10s, re-emitting the same `PUT_END` metadata.

The repeated metadata updates flood the etcd oplog. `etcd_mvcc_db_total_size_in_use_in_bytes` grows continuously; etcd keeps the last 1h of MVCC revisions (`--auto-compaction-retention=1h`). At ~1.2–1.3k oplog entries/s, 1h of history is ~1.9GB, which already exceeds the 2GiB quota and drives etcd memory to its 2Gi limit. etcd is OOMKilled or hits NOSPACE, leader lease renewal fails, master HA becomes unstable, and the failover/re-registration loop repeats.

Workaround validated in this environment: disable oplog and oplog snapshot (`--enable_oplog=false --enable_oplog_snapshot=false`) and run HA as a cold standby (`NoopStandbyController`), relying on vLLM re-registering SSD metadata. This avoids the etcd oplog/writer failure path but is not true HA state replication; the new leader starts empty and recovery time scales with the amount of SSD metadata.

## 摘要（中文）

在 **Mooncake 0.3.14、master HA（etcd oplog）叠加 SSD offload** 的部署中，如果 SSD 中已有大量 KV 对象（现场 600GB+、100k+ keys），一旦 master 重启或发生主备倒换，会出现：

1. vLLM 收到 `SEGMENT_NOT_FOUND`，触发全量 `ReRegisterOffloadedObjects` / `ScanMeta`；
2. 每次 `NotifyOffloadSuccess` 上报约 20k keys；
3. master 对每个 key 追加 `PUT_END` oplog；writer 的 4096 槽位被打满，`AddReplica` 返回 `TASK_PENDING_LIMIT_EXCEEDED`；
4. vLLM 每 10s 重试同一 bucket，重复写 oplog；
5. etcd 的 `etcd_mvcc_db_total_size_in_use_in_bytes` 持续增长，最终 etcd OOM 或打满 2GiB quota，master leader lease 无法续约，HA 无法恢复。

**重要**：日志里的 `TASK_PENDING_LIMIT_EXCEEDED` 在本路径中来自 `OrderedOpLogWriter::ReserveBatch`，不是 `ClientTaskManager` 的 pending task 限制。错误码复用导致该报错容易被误解。

临时规避方案（已验证）：`--enable_oplog=false --enable_oplog_snapshot=false`，standby 退化为 `NoopStandbyController`，作为冷备；倒换后新 master 为空，由 vLLM 扫描本地 SSD 并上报恢复。该方案牺牲真正的 HA 状态同步。

## 1. 现象

### master 日志

```
E... master_service.cpp:8580] Failed to add replica: error=TASK_PENDING_LIMIT_EXCEEDED,
client_id=..., tenant_id=default,
key=Qwen3-30B-A3B-w8a8@dcp:0@head_or_tp_rank:...@<hash>
```

### vLLM 日志（`/workspace/vllm_prefill.log` / `vllm_decode.log`）

```
OffloadObjectHeartbeat failed, error code is SEGMENT_NOT_FOUND
W... file_storage.cpp:919] OffloadObjectHeartbeat returned SEGMENT_NOT_FOUND,
attempting to re-register local disk segment and re-register object metadata
I... file_storage.cpp:949] Triggering background metadata rescan after LOCAL_DISK segment re-registration
I... file_storage.cpp:1545] ReRegisterOffloadedObjects: starting ScanMeta to re-register offloaded objects with master
E... file_storage.cpp:1583] ReRegisterOffloadedObjects: NotifyOffloadSuccess failed for batch 1 with <N> keys,
error: TASK_PENDING_LIMIT_EXCEEDED
E... file_storage.cpp:1605] ReRegisterOffloadedObjects: ScanMeta failed: TASK_PENDING_LIMIT_EXCEEDED
E... file_storage.cpp:886] Background metadata rescan retry failed: TASK_PENDING_LIMIT_EXCEEDED
I... file_storage.cpp:882] Retrying background metadata rescan
```

### etcd 指标

```
$ curl -s http://etcd-0-client...:2379/metrics | grep "^etcd_mvcc_db_total_size_in_use_in_bytes"
etcd_mvcc_db_total_size_in_use_in_bytes 3.36715776e+08
...
etcd_mvcc_db_total_size_in_use_in_bytes 6.07285248e+08   # 8 分钟从 336MB -> 607MB
```

现场观察（UTC 09:30–09:39 / 本地 17:30–17:39）：

- `etcd_mvcc_db_total_size_in_bytes`：1.555GB
- `db_total_size_in_use`：344MB → 605 → 607MB（约 +0.5MB/s）
- etcd live batch keys：331 → 123（master 的 floor/prune 仍在删除当前 batch keys）
- `etcd_debugging_mvcc_current_revision`：164,292；`compact_revision`：163,306
- `process_resident_memory_bytes`：2.087GB → 2.095GB（容器 limit 2Gi，仅剩 ~52MB）
- etcd-0/1/2 均出现过 `OOMKilled`（Exit Code 137，memory limit 2Gi）
- 前一轮 etcd compaction 时 in-use 曾达 1.2–1.3GB，随后 OOM

## 2. 复现方式

1. 部署 `mooncake-ha`：etcd 3 副本（`--quota-backend-bytes=2GiB`，`--auto-compaction-retention=1h`，memory limit 2Gi）；master 2 副本，`--enable_ha=true --enable_oplog=true --enable_oplog_snapshot=true --enable_offload=true`。
2. vLLM 开启 SSD offload（`enable_ssd_offload=true`），在 SSD 上积累大量对象（现场 ~600GB、100k+ keys）。
3. 让 master leader 重启 / 删除 leader pod，或重启 vLLM。
4. vLLM 会发现新 master 没有自己的 `LOCAL_DISK` segment，触发 `ReRegisterOffloadedObjects`。
5. 观察 master `TASK_PENDING_LIMIT_EXCEEDED`、vLLM `NotifyOffloadSuccess failed`、etcd `db_total_size_in_use` 持续增长。

## 3. 根因分析

### 3.1 `TASK_PENDING_LIMIT_EXCEEDED` 的真实来源

源码链路：

- `NotifyOffloadSuccess` 对每个 key 调 `AddReplicaForRetainedClient`（`master_service.cpp:8567`）。
- AddReplica 在 `master_service.cpp:5744` 调 `AppendOpLogVisibleBeforeDurable`，为每个 key 追加 `PUT_END` oplog。
- `AppendOpLogVisibleBeforeDurable`（`master_service.cpp:11875`）调用 `ordered_oplog_writer_->Reserve()`。
- `OrderedOpLogWriter::ReserveBatch`（`ordered_oplog_writer.cpp:284-288`）：

```cpp
if (entry_count > impl_->config.max_entries_per_batch ||
    impl_->open_waiting_slots >
        impl_->config.max_entries_per_batch - entry_count) {
    return tl::make_unexpected(ErrorCode::TASK_PENDING_LIMIT_EXCEEDED);
}
```

- `max_entries_per_batch = oplog_batch_max_entries_`（`master_service.cpp:11821`）；现场参数 `--oplog_batch_max_entries=4096`。
- vLLM 一次 `NotifyOffloadSuccess` 上报约 20,000 keys；writer 只能排队 4096；`AddReplica` 失败，`NotifyOffloadSuccess` 在 `master_service.cpp:8580` 打印错误并返回。
- **这不是 `ClientTaskManager`**：`task_manager.cpp:27-33` 也返回同名错误码，但那是 copy/move/evict 任务队列，与本路径无关。

### 3.2 为什么客户端会全量重扫且反复重试

- master 重启/倒换后，新 master 没有 vLLM 的 `LOCAL_DISK` segment 注册。
- vLLM `FileStorage` 的 `OffloadObjectHeartbeat` 返回 `SEGMENT_NOT_FOUND`（`file_storage.cpp:915-925`）。
- vLLM 自动 `MountLocalDiskSegment`、`ReportSsdCapacity`，设置 `metadata_resync_pending_`，异步执行 `ReRegisterOffloadedObjects`（`file_storage.cpp:945-961`）。
- `ReRegisterOffloadedObjects` 对本地 SSD 全量 `ScanMeta`，每个 bucket 调 `NotifyOffloadSuccess`（`file_storage.cpp:1544-1594`）。
- 当前 batch 大小约 20,000 keys（`MOONCAKE_OFFLOAD_SCANMETA_ITERATOR_KEYS_LIMIT` 默认 20000）。
- 失败后 `ReRegisterOffloadedObjects` 在 `file_storage.cpp:1588` 直接返回错误；客户端保持 `metadata_resync_pending_`，在 10s tick 中重试（`file_storage.cpp:881-891`），且每次从第一个 bucket 重新开始，永不推进到后续 bucket。
- master `AddReplica` 对 `replacing_existing` 仍然追加 `PUT_END`（`master_service.cpp:5712-5748`），因此每次重试都会把已成功的 key 重新写一遍 oplog。

### 3.3 为什么 etcd in-use 持续增长

抓取一个典型 oplog batch（`/oplog/<cluster>/batches/<id>`）：

- value 长度：1,622,873 bytes（约 1.6MB）
- 内含 4096 条 mutation，全部 `op=1`（`PUT_END`）
- 单条约 395 bytes；key 字符串约 160B，base64 replica descriptor 约 212B
- replica descriptor 包含 SSD offload endpoint，例如 `71.10.29.141:35147`

即 etcd 里增长的是 **HA oplog 的批量事件记录**，不是 KV 数据，也不是 master 的 59,963 个对象元数据：

- master 的对象快照只有 ~16MB 量级（几十万对象 × ~280B/对象，2 份）；
- etcd 的 0.6GB in-use 是 oplog batch values + 未压缩 revision/墓碑。

增长机制：

1. writer 每秒追加 ~1.2–1.3k 条 oplog（现场 `writer_durable_sequence` 从 15.3M 到 15.8M）；
2. 每条 ~395B → 约 0.5MB/s；
3. etcd `--auto-compaction-retention=1h`，1h 历史约 1.9GB，超过 2GiB quota；
4. master `BatchOpLogPruningCoordinator` 只删除**当前 batch keys**（`oplog_batch_storage.cpp:506-515` 的 range delete）；删除会产生墓碑，旧 revision 要等 etcd auto-compaction 才释放；
5. 现场证据：live batch keys 331 → 123（在删），但 in-use 344 → 607MB（在涨）。

### 3.4 为什么会拖垮 HA / lease

- etcd 2Gi 内存 limit + 1.555GB DB + 0.6GB in-use → RSS 接近 2.095GB，已多次 OOMKilled。
- 另外 2GiB quota 在持续写入下也可能被撑满；一旦 quota 满，etcd 进入 NOSPACE/只读，lease keepalive 写失败。
- master leader lease（`--ha_leader_lease_ttl_sec=5`）和 snapshot maintenance lease 都依赖 etcd：
  - lease 续约失败 → leader 主动降级；
  - standby 晋升同样需要 etcd 写/读；
  - HA 进入失效/反复倒换，vLLM 的 `Ping`/`Heartbeat`/`NotifyOffloadSuccess` 全部受影响。

## 4. 代码参考

| 模块 | 位置 | 说明 |
|---|---|---|
| Ordered oplog writer 限流 | `mooncake-store/src/ha/oplog/ordered_oplog_writer.cpp:284-288` | `open_waiting_slots` + `entry_count` 超过 `max_entries_per_batch` 返回 `TASK_PENDING_LIMIT_EXCEEDED` |
| AddReplica 写 oplog | `mooncake-store/src/master_service.cpp:5744-5748` | 每个 key 追加 `PUT_END`；`replacing_existing` 也追加 |
| oplog 提交 | `mooncake-store/src/master_service.cpp:11857-11890` | `AppendOpLogVisibleBeforeDurable` → `Reserve()` |
| NotifyOffloadSuccess 失败 | `mooncake-store/src/master_service.cpp:8567-8584` | `AddReplicaForRetainedClient` 失败时打印 `Failed to add replica` |
| vLLM 重扫 | `mooncake-store/src/file_storage.cpp:915-961`, `1544-1594` | `SEGMENT_NOT_FOUND` → remount + `ReRegisterOffloadedObjects` |
| vLLM 重试 | `mooncake-store/src/file_storage.cpp:881-891` | `metadata_resync_pending_` 每 10s 重试 |
| offload heartbeat | `mooncake-store/src/master_service.cpp:8329-8370` | `enable_offloading=false` 时清空 pending，不再下发新 offload |
| 快照/prune | `mooncake-store/src/ha/snapshot/batch_oplog/batch_oplog_pruning_coordinator.cpp:185-200` | floor = fallback，range delete；不压缩 etcd 1h 历史 |
| 删除 batch keys | `mooncake-store/src/ha/oplog/oplog_batch_storage.cpp:506-515` | `DeleteBatchesThrough` 只删当前 key；墓碑留到 etcd 压缩 |
| Noop standby | `mooncake-store/src/ha/standby_controller.cpp:468-481` | `enable_oplog=false` + `enable_oplog_snapshot=false` → `NoopStandbyController` |
| snapshot 依赖 oplog | `mooncake-store/src/ha/standby_controller.cpp:122-130` | `enable_oplog_snapshot=true` 但无 oplog 会导致启动异常 |
| task_manager 同名错误 | `mooncake-store/src/task_manager.cpp:27-33` | 与本路径无关，注意区分 |

## 5. 实测影响

### 5.1 `enable_oplog=true` 的故障现场

- master keys：~110k–136k（持续增长）
- SSD：~634–798GB
- master `Mem Storage`：~143GB/200GB
- writer durable sequence：15.3M → 15.8M（约 1.3k entries/s）
- 典型 oplog batch：4096 mutations / 1.62MB / 395B per mutation
- etcd DB：1.555GB / quota 2GiB；in-use 344→607MB（8min）
- etcd RSS：2.095GB / 2Gi limit；已 OOMKilled
- vLLM：`NotifyOffloadSuccess failed for batch 1 with 13,566 keys`，每 10s 重试
- 业务：master `TASK_PENDING` 持续，HA 不稳定

### 5.2 `enable_oplog=false` 冷备倒换实测

配置：`--enable_ha=true --enable_oplog=false --enable_oplog_snapshot=false`（Noop standby），SSD：798.12GB / 136,272 keys。

| 时间/阶段 | 结果 |
|---|---|
| 删除 leader `mooncake-master-0` | 22:40:02 |
| 新 leader `master-1` serving | ~22:40:07（约 5s） |
| 新 leader 元数据 80% | 22:40:16：102,126 keys / 598.39GB |
| 新 leader 元数据 100% | 22:41:16：136,212 keys / 798.12GB（约 74s 完成恢复） |
| vLLM lookup/get 停顿 | 22:40:04–22:41:00/08：约 56–64s |
| vLLM rescan | 22:40:08 起 `SEGMENT_NOT_FOUND` → `ScanMeta` → `NotifyOffloadSuccess`，batch 1/2（19,960 / 14,028 keys）约 0.2–0.3s 成功；无新的 `TASK_PENDING` |
| 新 leader DRAM | `Mem Storage 4.90GB`（旧 143.5GB DRAM KV 丢弃） |
| master RSS | 136k keys 时 347MB；4Gi limit 下 80TB 将不足 |
| etcd | 1.6GB DB，in-use 52MB，RSS 1.95GB，无 alarm |

**关键观察**：master 元数据到 80% 时 lookup/get 仍停顿；lookup/get 在 master 100% 之前（22:41:00/08）已开始恢复。说明停顿的主因是 **vLLM 客户端恢复**（remount + 多 rank ScanMeta + P/D connector + master client 重连），不是 master 最后 20% 元数据。

### 5.3 80TB 推算（按 798GB / 136k keys ≈ 100×）

| 指标 | 798GB / 136k | 80TB / 13.65M keys（估算） |
|---|---|---|
| leader 选举/新 leader serving | ~5s | ~5s（与数据量基本无关） |
| master 元数据恢复 | ~74s | **~2.0–2.1h**（线性估算） |
| 业务 lookup/get 中断 | ~56–64s | **~1.6–1.8h** |
| master RSS | 347MB | **~35GB**；当前 4Gi 会在恢复早期 OOM |
| SSD 数据恢复 | 798GB | 80TB |
| master AddReplica 吞吐 | ~2k keys/s | 13.65M / 2k ≈ **1.9h** |

**80TB 第一硬约束是 master 内存**：136k keys 已占 347MB；13.65M keys 约 35GB，必须先扩到 32–64Gi。否则 80TB 恢复会在中途 OOM，反复重启，永远无法完成。

## 6. 临时规避方案（已验证冷备倒换）

### 6.1 master 配置

```text
--enable_ha=true
--enable_oplog=false
--enable_oplog_snapshot=false
--enable_offload=true
```

- `enable_oplog=false` 后 `MasterService::enable_oplog_` 为 false，AddReplica 不再走 oplog writer；`TASK_PENDING_LIMIT_EXCEEDED` 路径消失。
- `enable_oplog_snapshot=false` 避免 snapshot 依赖 oplog 的启动异常。
- standby 由 `NoopStandbyController` 接管：`PromoteStandby()` 返回成功，但新 leader 对象表为空（现场日志 `Restored from standby: 0 objects, 0 segments`）。
- 倒换后由 vLLM 的 `ReRegisterOffloadedObjects` 扫描本地 SSD 并上报 master 恢复。

### 6.2 代价

- **不是真正 HA 热备**：standby 不同步对象表；倒换后必然有恢复窗口。
- **DRAM KV 丢弃**：新 leader `Mem Storage` 从 0 开始；旧 DRAM KV 不恢复。
- **恢复期间 lookup/get 对未恢复 key 全部 miss**：业务会重算；80TB 可达小时级。
- **master 内存必须按 SSD 元数据规模扩容**：80TB 需要 32–64Gi。

### 6.3 相关参数

- 每个 rank（本地 SSD `FileStorage`）独立：
  - `MOONCAKE_OFFLOAD_TOTAL_KEYS_LIMIT`：默认 10,000,000 keys/rank；不是整个 vLLM 服务的全局上限。
  - `MOONCAKE_OFFLOAD_TOTAL_SIZE_LIMIT_BYTES`：默认 2TB/rank；80TB / 8 rank 应设 ~10TB/rank。
  - `MOONCAKE_OFFLOAD_SCANMETA_ITERATOR_KEYS_LIMIT`：默认 20,000 keys/次 Scan；是单次 `NotifyOffloadSuccess` 的 batch size，不是总上限。
- 如果保留 `enable_oplog=true`：
  - 建议将 `MOONCAKE_OFFLOAD_SCANMETA_ITERATOR_KEYS_LIMIT` 设为 ≤4096（1024/2048/4096），避免 20k batch 打满 writer 的 4096 槽位；但这只是缓解，不是修复。
  - 同时需要客户端分片、失败不中止、指数退避，以及 master 幂等/背压。

### 6.4 etcd 侧止血

- 将 etcd memory limit 从 2Gi 提升到 4–8Gi。
- 将 `--auto-compaction-retention=1h` 降到 5m/10m；master snapshot 间隔 180s，5–10m 足够覆盖回放窗口。
- 如提高 quota/PVC，需同步扩容；风暴停止并 compaction 后执行 `etcdctl defrag`。
- 避免 master 与 vLLM 同时重启；先确认 master HA、etcd、snapshot/floor 健康，再启动 vLLM。

## 7. 长期修复建议

1. **客户端 `ReRegisterOffloadedObjects`**
   - 将 `NotifyOffloadSuccess` 的 key 列表分片（≤4096，最好 1024/2048）。
   - 单个分片失败不要中止整个 ScanMeta；记录失败 key 并继续后续 bucket。
   - 重试加指数退避/上限；只重扫缺失 segment/object，避免每 10s 全量重扫。
2. **master `AddReplica` / `NotifyOffloadSuccess`**
   - 幂等：同一个 client/segment 的 `LOCAL_DISK` replica 描述未变时，不追加 `PUT_END`。
   - 批量 oplog：使用 `AppendOpLogBatchWithDurableFinalize`，并保证 group ≤ `oplog_batch_max_entries`。
   - 将 SSD offload 元数据恢复放入单独的 control-plane / segment manifest，避免逐对象写数据 oplog。
3. **OrderedOpLogWriter**
   - `Reserve` 满时返回可重试的 backpressure/busy，而不是让整个 client batch 失败。
   - 或由客户端按 writer 容量主动分片/限流。
4. **HA snapshot/prune**
   - 明确 snapshot/floor 只删除 keys，不压缩 etcd 历史；需要与 etcd auto-compaction retention 联合设计。
   - 确保 standby 的 snapshot coordinator 在倒换后正常接管；监控 standby 的 `ha_snapshot_latest_age_seconds`，而不是 leader 的过期指标。
5. **容量与配置**
   - etcd 2GiB quota/2Gi 内存不适合 ~1k+ oplog entries/s × 1h；至少 5–10m retention 或 4–8GiB quota/内存。
   - 80TB：master 32–64Gi；每个 rank 的 `MOONCAKE_OFFLOAD_TOTAL_SIZE_LIMIT_BYTES` ≈ 10TB；`TOTAL_KEYS_LIMIT` 按每 rank key 数调整（默认 10M/rank，6MB/key 时 10TB/rank ≈1.7M keys，够用；更小 key 时需提高）。
   - 注意 eviction 策略：`MOONCAKE_OFFLOAD_BUCKET_EVICTION_POLICY=lru` 且 `max_total_size > 0` 时，`IsEnableOffloading()` 会一直返回 true，SSD 满时通过淘汰旧 bucket 继续写新 KV；如果 `NONE`，满时 `enable_offloading=false`，新 KV 不写 SSD（master 的 `--enable_offload=true` 不会覆盖该客户端本地判断）。

## 8. 监控建议

- master：
  - `Failed to add replica: error=TASK_PENDING_LIMIT_EXCEEDED` 计数；
  - `writer_stuck_range`、`writer_retry_count`、`writer_waiting_slots`、`writer_durable_sequence` 增长速率；
  - `Keys`、`SSD Storage`、`Mem Storage`。
- etcd：
  - `etcd_mvcc_db_total_size_in_use_in_bytes` 斜率；
  - `process_resident_memory_bytes` vs limit；
  - `etcd_mvcc_db_total_size_in_bytes` vs quota；
  - alarm、OOMKilled、leader change。
- vLLM：
  - `SEGMENT_NOT_FOUND` / `NotifyOffloadSuccess failed` / `ReRegisterOffloadedObjects` 计数；
  - `external_prefix_cache_queries_total`、`external_prefix_cache_hits_total`、`ascend_store_load_get_keys_total` 是否停滞；
  - `vllm_prefill.log` / `vllm_decode.log` 中 `TASK_PENDING`。
- HA：
  - `ha_snapshot_latest_age_seconds`（**standby** 的指标）；
  - `ha_snapshot_compaction_floor` / `etcd snapshot/latest`；
  - master leader lease 丢失事件。

## 9. 附录：现场数据与命令

### 9.1 现场 oplog batch 解析

```text
key   = /oplog/mooncake-ha-prod/batches/00000000000000115494
value = 1,622,873 bytes
mutations = 4096, op=1 (PUT_END)
per mutation ≈ 395 bytes
key string ≈ 160 bytes; base64 replica descriptor ≈ 212 bytes
descriptor contains SSD offload endpoint (e.g. <host>:<port>)
```

### 9.2 常用排查命令

```bash
# master 错误
kubectl logs -n mooncake-ha mooncake-master-1 --tail=2000 | grep TASK_PENDING

# etcd in-use 增长
kubectl exec -n mooncake-ha etcd-0 -- etcdctl endpoint status --cluster -w table
curl -s http://etcd-0-client...:2379/metrics | grep db_total_size_in_use

# vLLM rescan
kubectl exec -n mooncake-vllm <pod> -- grep -E "SEGMENT_NOT_FOUND|NotifyOffloadSuccess|ReRegisterOffloadedObjects" /workspace/vllm_prefill.log

# etcd 配额/告警
kubectl exec -n mooncake-ha etcd-0 -- etcdctl alarm list
```

### 9.3 关键配置（现场）

- etcd：`--quota-backend-bytes=2147483648`（2GiB）、`--auto-compaction-mode=periodic`、`--auto-compaction-retention=1h`、memory limit `2Gi`
- master：`--enable_ha=true`、`--ha_leader_lease_ttl_sec=5`、`--enable_oplog=true`（问题配置）/`false`（workaround）、`--oplog_batch_max_entries=4096`、`--snapshot_interval_seconds=180`、`--enable_offload=true`
- vLLM：`enable_ssd_offload=true`；现场 SSD 320GB→798GB；`MOONCAKE_OFFLOAD_BUCKET_EVICTION_POLICY=lru`；`MOONCAKE_OFFLOAD_TOTAL_SIZE_LIMIT_BYTES=400GiB/rank`；`MOONCAKE_OFFLOAD_SCANMETA_ITERATOR_KEYS_LIMIT` 未设置（默认 20000）

---

**Report date**: 2026-12-10  
**Reporter**: environment investigation / Mooncake 0.3.14 HA + SSD offload  
**Status**: Open — workaround (`enable_oplog=false` cold standby) validated; proper HA requires code/sizing fixes.
