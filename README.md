# Asterloop Control Tower

One notebook that runs the data pipeline for a made-up bus and freight company.

It pulls timetable, telemetry and fleet data from three sources, cleans it in SQL, quarantines bad records, works out delay risk, and writes files that only contain what changed. Run all cells. No credentials or network needed.

The company, data and rules are all invented. Built with AI assistance (ChatGPT).

## Flow

`params -> extract -> SQL cleanup -> joins -> rules -> rollup -> delay model -> output files -> publish`

## Run it

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter execute Asterloop_Transport_Control_Tower.ipynb
```

About 15 seconds on 2 cores, about 200 MB written to `./asterloop_runtime/`.

## Last checked, December 11, 2026

- 24,000 movements, 83,980 segment revisions, 240,600 event rows. 35 quality gates pass.
- First run sends 1,173 app updates. Running it again sends 0.
- 19 safety checks pass, including a deliberate crash and recovery.
- The delay model is off by about 8 minutes, against 22 for the baseline. The data follows a known rule, so this shows the method works, not that it would in real life.
- 110,000 movements run in about a minute (`evidence/scale_validation.json`).

## What it can't do

- The Snowflake reader has never touched a real account. SQLite stands in.
- One machine, one writer.
- Publishing only covers a local filesystem.
- Nothing confirms that an app actually loaded a file.

## More

[Product](docs/PRD.md) · [Architecture](docs/ARCHITECTURE.md) · [Decisions](docs/DECISIONS.md) · [Data](docs/DATA_DICTIONARY.md) · [Contributing](docs/CONTRIBUTING.md)
