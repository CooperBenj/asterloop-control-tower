# Data Dictionary

Everything here is synthetic. Timestamps are UTC; clocks are stored as epoch seconds
(`*_utc_s`).

## Source feeds

Three stores, six feeds. Identity is the key that must be unique per delivery.

| Feed | Store | Relation | Identity | Cursor field | Read as |
|---|---|---|---|---|---|
| `segments` | timetable | `movement_segments` | `segment_key`, `schedule_revision` | `amended_utc_s` | Bounded snapshot |
| `events` | motion | `segment_events` | `event_key`, `event_revision` | `ingested_utc_s` | Incremental, 72 h overlap |
| `vehicles` | assets | `vehicle_units` | `equipment_key` | `amended_utc_s` | Bounded snapshot |
| `outages` | assets | `equipment_unavailability` | `outage_key` | `amended_utc_s` | Bounded snapshot |
| `terminals` | timetable | `terminal_blackouts` | `blackout_key` | `amended_utc_s` | Bounded snapshot |
| `policies` | timetable | `service_dispatch_policies` | `service_family` | `amended_utc_s` | Bounded snapshot |

### `segments`

`segment_key`, `schedule_revision`, `movement_key`, `segment_order`, `expected_segments`,
`movement_leave_utc_s`, `route_key`, `service_family`, `equipment_key`, `origin_node_key`,
`arrival_node_key`, `planned_leave_utc_s`, `planned_arrive_utc_s`, `segment_km`,
`reserved_units`, `forecast_traffic`, `forecast_rain_mm`, `forecast_issue_utc_s`,
`service_state` (`SCHEDULED` or `CANCELLED`), `amended_utc_s`.

### `events`

`event_key`, `event_revision`, `segment_key`, `event_kind` (`READY`, `DEPARTED`, `ARRIVED`),
`occurred_utc_s`, `ingested_utc_s`, `odometer_delta_km`.

### `vehicles`, `outages`, `terminals`, `policies`

- `vehicles`: `equipment_key`, `unit_family`, `nominal_capacity`, `capacity_uom` (`SEATS` or `KG`), `operator_key`, `dispatch_owner` (`OWNED` or `PARTNER`), `amended_utc_s`
- `outages`: `outage_key`, `equipment_key`, `blocked_from_utc_s`, `blocked_until_utc_s`, `outage_reason`, `amended_utc_s`
- `terminals`: `blackout_key`, `node_key`, `closed_from_utc_s`, `closed_until_utc_s`, `amended_utc_s`
- `policies`: `service_family`, `delay_budget_minutes`, `forecast_age_limit_hours`, `amended_utc_s`

Service families are `INTERCITY_BUS` (capacity in seats) and `LINEHAUL_FREIGHT` (capacity in kilograms).

## Cache: `network_cache.sqlite`

| Tables | Holds |
|---|---|
| `raw_<feed>` | Landed copies of the six feeds. Writes are idempotent; cached event revisions are immutable |
| `work_segment_latest`, `work_segment_enriched`, `work_segment_valid` | Latest revision per segment, after reference joins, and after quarantine |
| `work_event_latest` | Latest revision per telemetry event |
| `work_quarantine`, `work_bad_movement` | Rejected segments with quality codes, and the movements they poison |
| `work_movement_base`, `work_motion_summary`, `work_movement` | Movement rollup with observed motion |
| `work_delay_scores` | `movement_key`, `estimated_delay_p50`, `estimated_delay_p90`, `advisory_method` |
| `work_transport_output` | One row per movement with dispatch action and reasons |
| `work_desired_payload`, `work_delivery_plan` | Per-destination payloads and the planned UPSERT and REMOVE rows |

### Quality codes (quarantine)

`INVALID_DISTANCE`, `INVALID_TIMETABLE`, `UNKNOWN_EQUIPMENT`, `WRONG_VEHICLE_FAMILY`,
`MISSING_DISPATCH_POLICY`, `NEGATIVE_BOOKING`, `INVALID_SEAT_UNITS`, `INVALID_FREIGHT_UNITS`,
`INVALID_SERVICE_FAMILY`, `INVALID_SERVICE_STATE`, `INVALID_DISPATCH_OWNER`, `INVALID_FORECAST`,
`INVALID_EVENT_ORDER`. Any code quarantines the entire movement.

### Dispatch actions

First match wins, in this order: `CANCEL`, `COMPLETE`, `HOLD` (maintenance, terminal closure or
double booking), `REPLAN_CAPACITY`, `REVIEW_TRACKING`, `REVIEW_FORECAST`, `REVIEW_DELAY`, else `READY`.

Reasons (pipe-separated): `SCHEDULE_CANCELLED`, `EQUIPMENT_UNAVAILABLE`, `TERMINAL_CLOSED`,
`EQUIPMENT_DOUBLE_BOOKED`, `CAPACITY_EXCEEDED`, `TRACKING_GAP`, `FORECAST_REVIEW`,
`OBSERVED_LATE`, `PREDICTED_DELAY`.

## Ledger: `delivery_ledger.sqlite`

| Table | Columns |
|---|---|
| `feed_progress` | `feed_alias` (PK), `landed_through_utc_s` |
| `release_register` | `package_key` (PK), `publication_state` (`PREPARED` or `PUBLISHED`), `manifest_sha256`, `snapshot_utc_s` |
| `target_versions` | `destination_key`, `movement_key` (PK together), `business_signature`, `change_sequence`, `active_flag`, `package_key` |

`target_versions` stores the **latest** signature per destination and movement, not a
history, so an A to B to A change is still published. `change_sequence` increases per target.

## Application contracts

Every destination gets common fields plus its own. Partner handoff omits model scores.

| Destination | Fields |
|---|---|
| Common | `movement_key`, `route_key`, `origin_node_key`, `arrival_node_key`, `departure_utc`, `arrival_utc`, `equipment_key`, `operator_key` |
| `bus_dispatch` | common + `booked_seats`, `seat_capacity`, `dispatch_action`, `dispatch_reasons`, `estimated_delay_p50`, `estimated_delay_p90` |
| `freight_execution` | common + `cargo_kg`, `payload_capacity_kg`, `route_distance_km`, `dispatch_action`, `dispatch_reasons`, `estimated_delay_p50`, `estimated_delay_p90` |
| `partner_handoff` | common + `service_family`, `reserved_units`, `capacity_uom` (releasable work only) |

Each delivered row adds `row_action` (`UPSERT` or `REMOVE`), `change_sequence`, `delivery_key`,
`payload_sha256` and `contract_version`. Delivery keys are stable on retry, not across
distinct business transitions.

## Release layout

```
releases/network-<hash>/
  _READY.json                 readiness marker with the manifest digest
  manifest.json               18 artifacts with paths, rows, bytes, sha256; contract and policy versions
  app_loads/<destination>/part-NNNNN.csv.gz
  contracts/app_schemas.json
  model/model_card.json
  observability/              quality_results, reconciliation, source_lineage (JSON)
  quarantine/part-NNNNN.csv.gz
  staging/service_family=<family>/departure_date_utc=<date>/part-NNNNN.csv.gz
  statistics/part-NNNNN.csv.gz   per-route on-time rate with Wilson 95% interval
```

Files are UTF-8 CSV, gzipped with deterministic headers, with explicit schemas. Text that
looks like a spreadsheet formula is rejected. Parquet is optional (`enable_parquet`).

## Quality gates

Thirty-five gates run on a default execution:

- Per feed: `<feed>_version_consistency`, `<feed>_bounded_fetch`, and `<feed>_not_empty` for segments, events, vehicles and policies
- Events: `events_cached_version_immutable`, `telemetry_freshness`, `telemetry_contract`
- Reference data: `reference_intervals`, `forecast_available_at_snapshot`
- Standardization: `reference_joins_preserve_grain`, `segment_reconciliation`, `quarantine_fraction`, `whole_movement_quarantine`
- Rollup: `movement_rollup_grain`, `distance_reconciliation`
- Model and output: `learning_memory_cap`, `temporal_sample_sizes`, `no_temporal_overlap`, `score_and_output_reconciliation`, `hold_precedence`, `capacity_rule_precedence`, `quantile_order`, `application_payload_whitelist`
