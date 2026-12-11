# Product Requirements

## What it is

A runnable reference for a notebook-orchestrated data pipeline. It is a code-and-evidence
artifact for engineers who want to read, run and adapt the controls: late-data cursors,
quarantine, quality gates, change detection and recoverable publication. It is not a
product, a service or a library.

## The scenario

Asterloop is a fictional intercity-bus and linehaul-freight network. Three upstream
warehouses (timetable, vehicle telemetry, fleet assets) feed dispatch applications and a
partner load file. All names, identifiers, records and policies are invented, and the data
is generated locally.

## In scope

- Extraction from three stores with bounded reads, retries and incremental cursors
- SQL standardization, reference joins and whole-movement quarantine
- Movement rollup with transportation-specific rules (seats and kilograms are not summed across segments)
- An advisory delay model, evaluated with chronological splits and constant baselines
- Per-application output contracts with version-aware change detection
- Checksummed, atomically published releases with a delivery ledger and crash recovery
- Executable safeguards: component checks, a replay test and a fault-injection test

## Out of scope

- Live warehouse reads (the Snowflake reader is written but untested)
- Scheduling (the notebook can be run by `nbclient` or a managed notebook job; none is configured)
- Route optimization, regulatory validation, tender acceptance, live dispatch
- Downstream acknowledgment, cloud-storage commit protocols, distributed compute

## Principles

- **Executable controls.** A control that is not tested by the notebook is documented as untested.
- **Honest about limits.** Every limit is in the notebook's section 14 and in this repo's README.
- **Synthetic by construction.** No real person, employer, system or record is needed or present.
- **Deterministic.** A frozen snapshot time and a fixed seed make a run reproducible.

## Known limitations

See the README's Limits section and [DECISIONS.md](./DECISIONS.md). The short version: single-node SQLite
stands in for the warehouses, publication is local-filesystem coordination, and all model
results describe synthetic data.
