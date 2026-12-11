# Asterloop Control Tower

A notebook-first ETL reference for a fictional intercity-bus and linehaul-freight network.

One Jupyter notebook pulls timetable, telemetry and fleet data from three upstream
warehouses, standardizes it in SQL, quarantines bad records, rolls segments up to
movements, scores delay risk, and publishes checksummed load files so each downstream
application only receives the rows that changed. **Run all cells** and it does the whole
job, with no credentials and no network.

Everything in it is invented: the company, the source objects, the identifiers, the
records and the dispatch rules. The data is generated locally. Built with AI assistance
(ChatGPT).

**Status: complete reference build (December 2026).** It runs end to end and its
claims have been re-run and checked. There is no active roadmap.

## How it works, briefly

`Parameters -> upstream extraction -> SQL standardization -> reference joins -> transport rules -> movement rollup -> advisory model -> output contracts -> atomic release and delivery ledger`

The notebook is the orchestrator. The controls are executable, not decorative: bounded
fetches, an ingestion-time cursor with a replay overlap, typed feed contracts, quarantine
of whole movements, row-count and grain gates, version-aware change detection, checksummed
manifests, crash recovery, and replay tests. A hard operational hold (maintenance, terminal
closure, double booking) can never be overridden by a model score.

## Run it

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter execute Asterloop_Transport_Control_Tower.ipynb   # or open it and Run All
```

The default run takes about 15 seconds on 2 CPU cores and writes about 200 MB to
`./asterloop_runtime/` (git-ignored). Set `ASTERLOOP_WORKSPACE` to put it elsewhere.
Details in [docs/CONTRIBUTING.md](./docs/CONTRIBUTING.md).

## What a run checks

Re-run on 2026-12-11 (see [`evidence/`](./evidence)):

- 24,000 movements, 83,980 segment revisions and 240,600 event rows; 35 data-quality gates pass.
- The first run publishes 1,173 application updates; an unchanged replay publishes 0.
- 19 safeguard checks pass, including a fault injection after the ledger commit and recovery on the next run.
- The advisory model's holdout error is about 8 minutes against about 22 for the baseline. The data is generated from a known rule, so this shows the evaluation mechanics, not real-world accuracy.
- A 110,000-movement run (1,102,982 event rows) passes the same gates in about a minute on 2 CPU cores: `evidence/scale_validation.json`.

## Limits

- The Snowflake reader is written but **not tested**. The default run uses local SQLite files in place of the warehouses.
- The SQLite backend is single node and single writer. This demonstrates orchestration and controls, not distributed compute.
- Publication is local-filesystem coordination, not a cross-cloud transaction.
- No downstream application acknowledges what it receives.
- Model results describe synthetic data only.

## Documentation

- [docs/PRD.md](./docs/PRD.md) — what it is, who it is for, and its known limitations
- [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md) — the system as actually built
- [docs/DECISIONS.md](./docs/DECISIONS.md) — the decision log, with rationale
- [docs/DATA_DICTIONARY.md](./docs/DATA_DICTIONARY.md) — feeds, tables, contracts and the release layout
- [docs/CONTRIBUTING.md](./docs/CONTRIBUTING.md) — local setup, the drills, regenerating the evidence

## Structure

- `Asterloop_Transport_Control_Tower.ipynb` — the pipeline, the tests and the executed outputs
- `evidence/` — validation and scale-run results from re-running the notebook
- `docs/` — this documentation set
- `requirements.txt` — the package versions it was re-run with
