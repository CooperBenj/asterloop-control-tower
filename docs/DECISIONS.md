# Decisions

What, why, and what it costs.

## Running

**The notebook runs everything.** Easy to read top to bottom and demo. No built-in scheduling.

**One lock per workspace.** Two runs can't fight over cursors. The second one fails after a second.

**No catch-all error handling.** A broken run should look broken.

**Frozen snapshot time.** Runs repeat. Changing it, or the data size, needs a new workspace.

## Reading

**SQLite instead of warehouses.** Anyone can run it without accounts. The Snowflake reader is written and untested.

**No custom SQL in warehouse mode.** Opt-in flag, fixed object names, key pairs, no passwords.

**Cursor on arrival time, not event time.** A 2:00 event can show up at 2:45. A cursor on event time would skip it for good. The last 72 hours are re-read too.

**Duplicates ignored, contradictions fatal.** Redelivery is normal. Two different rows under one key and version is a source bug.

**Cursors move only with a finished release.** A failed run skips nothing.

## Cleanup and rules

**Latest version first, then aggregate.**

**Time-range checks for maintenance and closures.** Joining on overlapping windows duplicates rows. A gate compares row counts to make sure.

**One bad segment quarantines the whole trip.** Half a trip looks complete to an app. Above 2% quarantined, the run fails. The default data quarantines 182 segments.

**Distance and time add up. Seats and kilograms don't.** Load is the busiest segment.

**Holds beat the model.** Maintenance, closures and double booking hold. Over capacity means replan. A score never overrides either.

## Model

**Advice only.** It uses what's known before departure. Actual arrivals are labels, never inputs.

**Split by time, pick on validation, report holdout.** Compared against a constant baseline.

**Capped sample, 30,000 rows.** Keeps memory sane.

**The 90th percentile is an estimate.** Not calibrated, and the data is fake anyway.

## Output

**Each app gets only its own fields.** Partners see no model scores and only releasable work.

**Store the latest signature, not all of them.** A -> B -> A still publishes. Removed or blocked work sends `REMOVE`. First run 1,173 updates, replay 0.

**Publish in steps.** Verify, rename, mark `PREPARED`, write `_READY.json`, mark `PUBLISHED`. A crash in the middle finishes next run.

**Same content, same bytes.** No timestamps in gzip headers. Formula-like text is rejected.

**Checksum everything.** Tampering fails verification.

## Evidence

The files in `evidence/` come from re-running the notebook on December 11, 2026. Counts matched. Model error moved from 8.03 to 8.04 minutes, down to library versions. The big run changed one parameter.

The notebook was built with ChatGPT.

## Skipped

A distributed engine, a cloud publisher, and downstream confirmation. Each would need accounts or systems that don't exist here.
