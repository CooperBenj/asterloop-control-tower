# Contributing

Local setup, the checks worth running, and how the evidence files were produced.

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

Three one-parameter or one-flag changes show the controls working. Each was run on
2026-12-11.

| Drill | Change | Expected result |
|---|---|---|
| Quarantine ceiling | `quarantine_ceiling=0.001` in a fresh workspace | The job stops at the `quarantine_fraction` gate and publishes nothing |
| Fixture drift | Change `synthetic_movements` against an existing workspace | The job stops with "Synthetic fixture parameters changed; choose a new workspace." |
| Crash after commit | `inject_after_prepare=True` | The release is left `PREPARED` with no `_READY.json`; the next run recovers it to `PUBLISHED` and adds no duplicate changes |

The notebook's own tamper test (`tampered_artifact_rejected`) covers manifest verification.

## Regenerating the evidence

`evidence/validation_report.json` is the notebook's own safeguard output from a default run
(component checks, recovery result, package versions, and what was not exercised).
`evidence/scale_validation.json` comes from the same notebook with `synthetic_movements`
set to 110,000 and a fresh workspace. Nothing else was changed. Re-generate both after
changing a contract, a rule or a package version, and keep the "not tested" list honest.

## Style

- A new rule becomes a gate or a component check, or it is documented as untested.
- Keep fixtures synthetic. No real names, identifiers, hosts or credentials, and none in the examples.
- The notebook stays one file in the order the data moves.
- Record a decision, including a reversed one, in [DECISIONS.md](./DECISIONS.md).
