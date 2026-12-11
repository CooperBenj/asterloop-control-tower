# Architecture

The system as built. One notebook, six feeds from three stores, two local SQLite
databases for state, and a release directory per run.

## Flow

`Parameters -> extract -> standardize and quarantine -> roll up -> score -> plan changes -> publish`

| Stage (journal name) | What it does |
|---|---|
| `initialize_and_recover` | Creates the ledger, completes any release left `PREPARED` by a crashed run, builds the synthetic upstream stores |
| `extract_upstream_feeds` | Reads six feeds in bounded batches and lands them in the cache |
| `standardize_and_quarantine` | Latest revision per key, reference joins, interval checks, quality codes, whole-movement quarantine, gates |
| `rollup_transport_movements` | Segments to movements: additive distance and time, peak load and utilization |
| `train_and_evaluate_advisory_models` | Median and 90th-percentile delay models against constant baselines |
| `score_and_apply_dispatch_policies` | Scores the operational window; sets the dispatch action and reasons |
| `build_application_change_sets` | Per-destination payloads and hashes; UPSERT and REMOVE against the ledger |
| `publish_and_commit_delivery_state` | Files, manifest, atomic rename, ledger commit, readiness marker |

The run is wrapped in a workspace file lock and a stage journal. A failed stage logs
`stage_failed`, the job logs `job_failed`, and the error is raised; nothing downstream runs.

## Sources

Three independent stores, six feeds. In synthetic mode these are local SQLite files; in
warehouse mode they are three separately configured Snowflake profiles reading fixed,
validated object names.

| Store | Feeds | Read as |
|---|---|---|
| `timetable` | `segments`, `terminals`, `policies` | Bounded snapshot |
| `motion` | `events` | Incremental by ingestion time, 72-hour replay overlap |
| `assets` | `vehicles`, `outages` | Bounded snapshot |

Every feed has an explicit row grain, identity key and cursor field (see
[DATA_DICTIONARY.md](./DATA_DICTIONARY.md)). Exact duplicate deliveries are harmless. Different
content at an identical key and version stops the job.

## State

- `network_cache.sqlite` holds landed raw feeds (`raw_*`) and the stage tables (`work_*`). Raw-cache writes are idempotent.
- `delivery_ledger.sqlite` holds `feed_progress` (cursors), `release_register` (release state) and `target_versions` (the latest delivered signature per destination and movement).
- Cursors advance only with a prepared, recoverable release, so a failed run never moves them.

## Release

Each release is a directory named by package key. Publication is a recoverable state machine:

1. Write and verify files in `pending/`
2. Atomically rename the directory into `releases/`
3. Commit the ledger entry as `PREPARED`
4. Write `_READY.json`
5. Mark `PUBLISHED`

Consumers ignore any directory without a valid `_READY.json`. On startup, any `PREPARED`
release is completed before new change detection runs. The layout is in the data dictionary.

## Configuration

Settings live in one frozen dataclass, `NetworkRun`.

| Parameter | Default | Purpose |
|---|---|---|
| `source_mode` | `synthetic` | `synthetic` or `snowflake` |
| `snapshot_utc` | `2026-11-18T12:00:00Z` | Frozen data boundary, not wall-clock time |
| `synthetic_movements` | 24,000 | Fixture size |
| `random_seed` | 74029 | Fixture determinism |
| `learning_days` / `forward_hours` / `recent_hours` | 56 / 48 / 6 | History, forward and recent windows |
| `replay_hours` | 72 | Event cursor overlap |
| `fetch_rows` / `file_rows` | 10,000 / 50,000 | Read batch and output shard sizes |
| `learning_row_cap` | 30,000 | Rows that enter pandas and scikit-learn |
| `quarantine_ceiling` | 0.02 | Maximum quarantined fraction of segments |
| `source_attempts` | 3 | Retries for transient read errors |
| `enable_advisory_model` / `enable_parquet` | true / false | Optional stages |

Environment: `ASTERLOOP_WORKSPACE` sets the workspace. Warehouse mode additionally needs
`ASTERLOOP_ENABLE_WAREHOUSE_READS=YES` and, per store prefix (`ASTERLOOP_TIMETABLE_`,
`ASTERLOOP_MOTION_`, `ASTERLOOP_ASSETS_`), an account, user, warehouse, role and private key
file. Credentials are key-pair; no cell takes a password.

## Deployment boundary

The notebook is the orchestrator. A scheduler can run it with `nbclient` or a managed
notebook job. The SQLite backend is single node and single writer, so at large volumes the
same contracts and SQL stages belong in the upstream warehouse or an approved distributed
engine, benchmarked separately. Cloud object stores need their own immutable-object commit
protocol; the local atomic rename does not transfer.
