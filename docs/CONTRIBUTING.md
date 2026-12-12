# Contributing

## Setup

Python 3.12 or newer.

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

`requirements.txt` pins the versions the notebook was last re-run with. Optional packages
(`pyarrow` for Parquet, `snowflake-connector-python` for warehouse mode) are commented
there and are not needed for the default run.

## Run it

```bash
jupyter execute Asterloop_Transport_Control_Tower.ipynb
```

Or open the notebook and **Run All**. A default run takes about 15 seconds on 2 CPU cores
and writes about 200 MB under `./asterloop_runtime/`. Set `ASTERLOOP_WORKSPACE` to move it.
Each execution writes a JSONL journal to `logs/`, a summary to
`latest_execution_summary.json`, and a release folder under `releases/`.

The workspace belongs to one dataset. Delete it, or point `ASTERLOOP_WORKSPACE` somewhere
new, before changing `synthetic_movements`, `random_seed` or `snapshot_utc`.

## What a clean run looks like

- Status `SUCCEEDED`, 35 quality gates passed
- 83,980 segment revisions and 240,600 event rows
- 1,173 application updates on the first run, 0 on an unchanged replay
- 19 safeguard checks pass, including the crash-recovery test

## The drills

Three small changes that break things on purpose. All run December 11, 2026.

| Drill | Change | Expected result |
|---|---|---|
| Quarantine ceiling | `quarantine_ceiling=0.001` in a fresh workspace | The job stops at the `quarantine_fraction` gate and publishes nothing |
| Fixture drift | Change `synthetic_movements` against an existing workspace | The job stops with "Synthetic fixture parameters changed; choose a new workspace." |
| Crash after commit | `inject_after_prepare=True` | The release is left `PREPARED` with no `_READY.json`; the next run recovers it to `PUBLISHED` and adds no duplicate changes |

The notebook's own tamper test (`tampered_artifact_rejected`) covers manifest verification.

## Evidence files

`validation_report.json` is from a default run. `scale_validation.json` is the same with `synthetic_movements` at 110,000 in a new workspace. Redo both after changing a rule, contract or package version.

## House rules

- New rule, new test. Or write down that it's untested.
- Fake data only. No real names, hosts or credentials.
- One notebook, in the order the data moves.
- Log decisions in [DECISIONS.md](./DECISIONS.md).
