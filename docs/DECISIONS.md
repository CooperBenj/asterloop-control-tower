# Architecture Decision Log

Each entry is a decision, the reason for it, and what it costs. Entries marked *verified*
were checked by re-running the notebook.

## Orchestration

- **The notebook is the orchestrator, not a framework.** One file, **Run all cells**, in the order the data moves. The pipeline is easy to read top to bottom, easy to demo live, and every stage's output is visible. The cost is that scheduling is not built in: a scheduler can run the notebook with `nbclient` or a managed notebook job, but none is configured, and the notebook says so.
- **A workspace file lock covers extraction through publication.** Cursors and delivery state cannot race between two local runs. The lock waits one second, then the second run fails instead of queueing.
- **No broad exception handler.** A failed stage logs `stage_failed`, the job logs `job_failed`, and the error is raised. A broken run cannot look like a good one, and nothing downstream runs. Each execution keeps its own JSONL journal either way.
- **The snapshot time is frozen, not the wall clock.** `snapshot_utc` is the data boundary, so a rerun is reproducible. Changing the frozen snapshot or the fixture size in an existing workspace stops with "Synthetic fixture parameters changed; choose a new workspace", because cursors and the ledger belong to one dataset. *Verified.*

## Extraction

- **SQLite stands in for the three warehouses.** The notebook runs anywhere with no credentials or network, which is what makes it runnable by a reviewer. The Snowflake reader is written (three connection profiles, fixed validated object names, key-pair auth, bounded `fetchmany`) but **not tested**, and the notebook and README say so. The SQLite backend is single node and single writer, so it demonstrates controls, not distributed compute.
- **Warehouse mode is opt-in and never takes arbitrary SQL.** It requires `ASTERLOOP_ENABLE_WAREHOUSE_READS=YES`, reads only fixed object names that are validated, and uses key-pair credentials from the environment. There are no notebook passwords.
- **The event cursor tracks ingestion time, not event time.** A vehicle event can occur at 2:00 and land at 2:45. A cursor on occurrence time would skip it forever. The reader also re-reads the last 72 hours (`replay_hours`) so late and revised rows are caught. The fixture includes late arrivals on purpose.
- **Exact duplicates are harmless; contradictions stop the job.** Redelivery is normal in real feeds. Two different rows at the same key and version mean a source bug, so the `*_version_consistency` gate fails rather than picking one. Cached event revisions are also immutable (`events_cached_version_immutable`).
- **Cursors advance only with a prepared, recoverable release.** Raw-cache writes are idempotent, but `feed_progress` moves with the ledger commit, so a failed run cannot skip data.

## Standardization and rollup

- **Latest version is chosen before aggregation.** Revisions are resolved with a `NOT EXISTS` newer-revision check, then everything downstream works on one row per key.
- **Maintenance and terminal checks use interval predicates, not joins.** A join on overlapping windows multiplies segment rows. `reference_joins_preserve_grain` compares row counts before and after enrichment to prove nothing fanned out.
- **One bad segment quarantines the whole movement.** A trip with a missing leg looks complete to an application, so partial fragments are never released. Quarantine is capped at 2% of segments (`quarantine_ceiling`); above that the run fails instead of publishing a thin slice. In the default fixture, 182 segments are quarantined. *Verified.*
- **Distance and time add across segments; seats and kilograms do not.** Booked load and utilization use the peak segment value. Summing capacity across the legs of one trip overstates it. A movement is complete only when every segment has arrived.
- **Hard holds always beat the model.** Maintenance overlap, terminal closure and equipment double booking produce `HOLD`; capacity above the vehicle limit produces `REPLAN_CAPACITY`. The `hold_precedence` and `capacity_rule_precedence` gates fail the run if a score ever overrides them. These rules are fictional operating assumptions, not regulatory standards.

## Advisory model

- **The model advises; rules decide.** It estimates final-arrival delay (median and 90th percentile) from **pre-departure** information only: the schedule and the weather and traffic forecasts. Realized arrival times are labels, never features. A forecast issued after departure, or older than the policy limit, is flagged `forecast_unusable`.
- **Chronological splits, purged at the boundary, validation-only selection.** Whole movements are split into training, validation and an untouched holdout window. Model choice uses validation only; holdout metrics are reported, not tuned on. Each model is compared with a constant training baseline.
- **Only a capped sample enters pandas and scikit-learn.** `learning_row_cap` (30,000) bounds memory, and `learning_memory_cap` is a gate.
- **The 90th percentile is an estimate, not a guarantee.** Holdout coverage is reported, but the notebook does not claim calibration. All accuracy results describe synthetic data generated from a known rule, so they show the evaluation mechanics only. Route on-time rates carry Wilson 95% intervals.

## Output and release

- **Each destination gets an explicit field whitelist.** Bus dispatch, freight execution and the partner handoff receive different fields. The partner file omits model scores and contains only releasable work. `application_payload_whitelist` is a gate.
- **The ledger stores the latest signature, not every signature.** Change detection hashes each payload. A changed or new row is an `UPSERT`; a row that disappears, expires, becomes blocked or is quarantined becomes a `REMOVE` tombstone. Storing only the latest signature means A to B to A is published correctly. A per-target sequence lets consumers reject older deliveries. *Verified: first run 1,173 updates, replay 0.*
- **Publication is a state machine, not a copy.** Verify files, rename the directory atomically, commit `PREPARED` to the ledger, write `_READY.json`, mark `PUBLISHED`. Consumers ignore directories without a valid marker, and startup completes any `PREPARED` release before new change detection. A fault injection right after the commit and a rerun confirm recovery with no duplicated changes. *Verified.*
- **Files are deterministic and safe to load.** Gzip headers carry no timestamp, so identical content gives identical bytes. Text fields that look like spreadsheet formulas are rejected instead of silently altering a machine-load identifier. Compressed CSV is the exercised default; Parquet is optional and uses the same bounded batches.
- **Every artifact is checksummed, and tampering is detected.** The manifest holds a SHA-256 per file and `_READY.json` holds the manifest digest. `verify_release` raises on any mismatch.

## What the evidence is

- **The `evidence/` files come from re-running the notebook, not from the original author's run.** The notebook's own claims were re-checked on 2026-12-11 with pinned package versions. The default run matched on every count. The model's holdout error differed in the second decimal place (8.04 against 8.03 minutes), which comes from library versions. The 110,000-movement run was produced by changing one parameter (`synthetic_movements`) and nothing else.
- **Built with AI assistance.** The notebook was produced with ChatGPT. This repository states that plainly, and the controls are documented well enough to be read and challenged.

## Considered and not done

- **A distributed engine or real warehouse for the default run.** It would make the reference unrunnable without accounts. The same SQL stages and contracts are meant to move into a warehouse; that deployment needs its own benchmark.
- **A cloud object-store publisher.** The local atomic rename does not transfer. S3, Azure Blob and GCS need an immutable-object and manifest commit protocol, which is not built here.
- **Downstream acknowledgment.** Publishing a file is not a claim that an application loaded it. Consumers must apply sequence-aware upserts and removals.
