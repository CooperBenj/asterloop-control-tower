# CLAUDE.md

Guidance for AI coding assistants working in this repository.

## Project

**Status: complete reference build (December 2026). There is no active roadmap and no
backlog.** Read this repo as "here is what exists and works". If asked to make a change,
make the change asked for and do not infer a broader programme of work.

Asterloop Control Tower is one Jupyter notebook that runs a fictional bus and freight
ETL end to end on locally generated synthetic data. Everything in it is invented.

Full documentation lives in `docs/`, not here:
- `docs/PRD.md`: scope and known limitations
- `docs/ARCHITECTURE.md`: stages, state, release, configuration
- `docs/DECISIONS.md`: decision log with rationale. **Read before proposing** a distributed engine, a cloud publisher, or relaxing a hard hold.
- `docs/DATA_DICTIONARY.md`: feeds, tables, contracts, release layout, quality gates
- `docs/CONTRIBUTING.md`: setup, run, drills, regenerating evidence

## Commands

```
pip install -r requirements.txt
jupyter execute Asterloop_Transport_Control_Tower.ipynb
```

There is no separate test suite. The tests are inside the notebook (component checks, a
replay test, a fault-injection test). A run that exits cleanly with status `SUCCEEDED`
has passed them; check the 35-gate count and the 19 safeguard checks.

## Notes

- **Keep it synthetic.** Do not add real names, hosts, credentials or records.
- **The Snowflake reader is untested.** Do not describe it as verified.
- **Hard holds beat the model.** Never let a score override `HOLD` or `REPLAN_CAPACITY`.
- **The workspace is tied to one dataset.** Use a fresh `ASTERLOOP_WORKSPACE` after changing fixture parameters.
- **Edit the notebook in place.** Keep the one-file, top-to-bottom structure, and re-run all cells before committing.
- **Git:** commit to `main`; the repository has no deployment.
