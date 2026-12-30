# SlateDB fork for Cairnflow

This branch is a fork of [SlateDB](https://github.com/slatedb/slatedb) `v0.18.1`
with patches that [Cairnflow](https://github.com/cairnflowdev/cairnflow) needs.
It is licensed under the Apache License 2.0, like
SlateDB; see `LICENSE`. The files listed below were modified by the Cairnflow
authors; every other file is unchanged from `v0.18.1`.

We intend to upstream these patches and drop the fork. Status per patch is
below; "fork only" means the change exists only to serve Cairnflow and has not
been proposed upstream yet.

## Patches (in order, on top of `v0.18.1`)

| Patch | What it does | Upstream |
|---|---|---|
| Probe the real WAL tail before a clone accepts a source | A clone of an open database checked only the WAL IDs in the stored manifest and could drop writes already durable in the WAL. | fork only |
| Project a clone source on more than one key range | `CloneSourceSpec::projection_ranges`: a source can keep several key ranges (a tenant spread over several region-tagged ranges). | fork only |
| Wake the in-process compactor and writer with signals instead of polls | Compactor coordinator, worker and writer in one process notify each other instead of waiting for poll ticks. | fork only |
| Copy the WAL tail when a clone takes the latest state | A clone without an explicit checkpoint now copies durable WAL entries written after the manifest's WAL range. | fork only |
| Run the WAL flush timer only while the current WAL holds entries | Removes idle wake-ups (many idle databases in one process). | fork only |
| Add WAL names, a shared-WAL GC contract, and a streaming DbReader | Additive extensions of the pluggable WAL (RFC 0030): a WAL name in the manifest (`ManifestV2` field 18), GC hooks for a WAL shared by many databases, a streaming reader. | issue planned for the manifest field |
| Reclaim jobs of dead workers on the commit tick | A dead worker's compaction job no longer blocks L0 compactions until the next manifest poll. | fork only |
| Let an in-process garbage collector skip passes while idle | `GarbageCollectorOptions::idle_skip_max`. | fork only |
| Export `estimate_visible_size` of `SsTableView` and `SortedRun` | Size estimates for projected clones from outside the crate. | PR drafted |
| Name the final checkpoint of a clone after the clone path | Lets a cleanup tool find the checkpoint a failed clone left on its source. Plus its test. | PR drafted (test to rewrite for the multi-source clone API) |
| Let a latest metadata read skip the GC boundary GET within a trust window | One GET less per poll of an unchanged manifest. | fork only |
| Add a flag that closes a database for writes | `ManifestV2.closed` (field 19), `Admin::close_for_writes`, `close_for_writes_at_epoch`, `reopen_for_writes_at_epoch`. | issue planned for the manifest field |
| Pin the vtable slots of `wal_name` and `closed` | A test that fails if a rebase moves the two fork fields. | fork only |
| Add a spawn hook that runs spawned tasks in a caller scope | Process-wide hook so an embedding application can scope SlateDB's background tasks (used for deterministic simulation and metrics). | fork only |
| Add `Db::wake_compactor` | Runs a compaction submitted with `Admin::submit_compaction` without waiting for the coordinator's poll. | fork only |
| Test that a retry of an applied final commit raises no signal | Regression test for the compactor's restart path. | fork only |
| Run one compaction job per destination | Two external submissions (`Admin::submit_compaction`) that name one destination were both promoted and claimed; the executor panicked and the database failed at every later open. Promotion, reclaim and the worker's claim now keep one job per destination. Plus a fix of a test that depended on the order of two ids made in one millisecond. | fork only |
| Record the final status of each finished compaction once | A job that finished after a job with a higher id left the `.compactions` ledger without any stored version saying how it ended; the next stored version now keeps it once. | fork only |
| Add `DbBuilder::with_flush_runtime` | Runs `MemtableFlusher` (L0 SST uploaders, tracker and manifest writer) on a separate runtime from the caller's batch-writer runtime. | fork only |
| Skip `WriteBatch::keys()` allocation when no transactions are active and add `WriteBatch::delete_bytes` | Fast path in `TransactionManager::commit_write_batch` takes a read lock when `active_txns` is empty to advance `committed_seq` without cloning a `HashSet<Bytes>`; `delete_bytes` avoids copying an already-owned key. | fork only |
| Add `CompactorBuilder::with_concurrency_semaphore` | Bounds total concurrent subcompactions across all range databases sharing one node so a single hot range can burst while many ranges compacting together stay within RAM limits. | fork only |
| Probe local disk cache for compactor reads (`GetAction::Probe`) | Serves freshly flushed L0 SSTs from local disk cache during compaction without populating the cache on misses; validation retries still refetch from upstream (`DC2`). | fork only |
| Embedded in-process compaction fast path (`CompactorOptions::embedded_fast_path`) | Keeps routine scheduler-proposed compactions in memory on the embedded coordinator+executor with zero `.compactions` PUT/GETs while keeping external `Admin::submit_compaction` jobs on `.compactions`; protects in-flight outputs from GC via `EmbeddedCompactionState` (compactor-epoch fence + local active watermark) and `local_job_spill_after` (monotonic with RFC-0029 and bypassing `Submitted` dst-collision), exempts live embedded jobs from `reclaim_stale_workers`, marks spilled local jobs `Failed` on graceful `cleanup()`, and retries transiently failed external jobs up to 3 times on `LogStats` ticks without killing the dispatcher. | fork only |
| Opt-in shared clone `DbCache` scoping (`DbBuilder::with_shared_clone_cache`, `DbReaderBuilder::with_shared_clone_cache`) and zero-alloc `spawn_hook` | Off by default so upstream `db_cache_id` isolation across distinct stores is preserved; when enabled on a single-store fleet, scopes cache keys by each SST's origin `compacted` directory so split/merge siblings reuse cached parent SST blocks. `spawn_hook::Scoped` uses structural pinning with zero heap allocation. | fork only |
| Coalesce same-interval GC tasks into a single cycle, add `GarbageCollectorOptions::initial_delay`, skip idle Pass 2 (only after a successful pass), and add `GarbageCollectorBuilder::with_boundary_trust_window` | Cuts redundant expired-checkpoint and manifest reads per GC cycle, avoids startup GC bursts across many ranges, skips the second idle GC pass only once Pass 1 succeeds after `min_age` (so a transient Pass 1 failure never suppresses GC for `idle_skip_max`), and avoids over-counting `object_store_cache_part_hits` on partial-hit `Probe` misses. | fork only |
| Hot-read fast path (`KVTable::get_point`, inline `max_seq` on `MemTableIterator`, and collapsed `DbIterator` stack) | Point lookups check active and immutable memtables directly via `SkipMap::lower_bound` (skipping `DbIterator`/`GetIterator` construction on memtable hits and zero-SST misses); range scans filter `max_seq` inline in `MemTableIterator`, reject unconfigured merge operands inline in `DbIterator`, omit empty `WriteBatch`/`Segment` arms, and flatten scan arms into a single top-level `MergeIterator` (always keeping one `MergeIterator` so multi-version keys and tombstones still deduplicate). | fork only |
| Vendor-namespaced manifest envelope (`0xCF02`) | `DbBuilder::with_manifest_envelope`, `AdminBuilder::with_manifest_envelope`, `CloneBuilder::with_manifest_envelope`: stores `closed` and `wal_name` in a length-prefixed Cairnflow envelope header wrapping a vanilla upstream `ManifestV2` (`0x0002`, without vtable slots 40/42) in the same CAS object, while decoding V1, legacy V2 (slots 40/42), and `0xCF02` transparently. | fork only |
| Separate GC & boundary-trust clock (`DbBuilder::with_gc_clock`) | Allows passing the node's own clock for `GarbageCollector` (SST/manifest age and checkpoint expiry) and `ManifestStore`/`CompactionsStore` `boundary_trust_window` separately from a monotonic writer `FloorClock` pinned ahead after failover. | fork only |

`git diff v0.18.1 <this branch>` lists the modified files.
