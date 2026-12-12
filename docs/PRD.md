# Product

A working example of the unglamorous parts of a data pipeline: late data, bad records, not sending the same thing twice, and surviving a crash. It is not a product or a library.

## Scenario

Asterloop runs intercity buses and freight. It does not exist. Timetable, telemetry and fleet data feed dispatch apps and a partner file.

## In

- Batched, retried, incremental reads
- SQL cleanup, joins, quarantine of whole movements
- Trip rules (seats and kilograms are not added across segments)
- A delay model that only advises
- Per-app output, only what changed
- Checksummed releases with crash recovery
- Tests for all of it, inside the notebook

## Out

Live warehouse reads, scheduling, route optimization, regulatory checks, live dispatch, downstream confirmation, cloud storage, distributed compute.

## Rules I held to

- If the notebook doesn't test it, the docs say it's untested.
- No real people, companies or records.
- Same inputs, same run. Snapshot time and seed are fixed.
