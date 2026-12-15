# Asterloop pipeline

A data pipeline for a made-up intercity bus company, in one Jupyter notebook using Python and SQL.

Asterloop runs 30 routes between 12 cities in Texas, Oklahoma and Louisiana with 64 coaches. Three systems send it data: the scheduling system drops a CSV per day on an SFTP folder, the GPS trackers report through a paginated API, and fleet management is a small database. The notebook takes all of that through the data engineering lifecycle (generation, ingestion, storage, transformation, serving) and ends with partitioned files and a manifest that another system can pick up.

The company and data are fake, but the data has the problems real feeds have. Days get re-sent with corrections. A column gets renamed partway through. GPS events arrive twice, or a day late, and older trackers send epoch milliseconds instead of ISO timestamps. Daylight saving ends in the middle of the data. A few records are just wrong: no vehicle, more seats sold than the coach has, arrival before departure.

## What it does

Ingestion uses a different pattern for each source. Files are loaded once, tracked by checksum. The API is read with a cursor on when events were received, not when they happened, so late uploads aren't skipped. The fleet table is copied whole. Everything is kept untouched in a raw folder before any cleaning.

Cleaning happens in SQL. It standardizes IDs, converts every timestamp to UTC, keeps the latest version of each trip, and removes duplicate events. Records that break a rule are set aside in a table with the reason. Every run checks that the row counts add up, for example raw trips equal older versions plus clean trips plus rejected trips. Check results are stored, and a failed check stops the run before anything is served.

The modeled layer is a small star schema with a trip fact table, route and vehicle dimensions, and a daily on-time summary by route. The fact table loads incrementally and only takes rows that actually changed. Serving rewrites just the days that changed and writes a manifest last, so consumers know a run finished.

The notebook runs the pipeline three times to show that re-running is safe. The first run loads everything. The second, at the same moment, changes nothing. The third is the next morning and picks up one new day plus late data for the day before.

## From the last run

- First run: 109 files, 11,157 GPS events, 5,550 clean trips. 60 trips and 145 events were set aside with reasons.
- Second run: no new files, no trip changes, nothing re-served. One event was read again because of the cursor overlap and dropped as a duplicate.
- Third run: 2 new files, 102 new trips and 7 changed ones, 2 days re-served.
- All 11 checks passed on every run.

## On AWS

The notebook is the local version of this setup. The SFTP folder and the raw copies would be S3 buckets. Ingestion would be Lambda or Glue jobs. The warehouse would be Redshift, or Glue tables queried with Athena. Step Functions or Airflow on MWAA would run the stages, started each morning by EventBridge. The served files would go to an S3 prefix that consumers watch. None of that is deployed. It all runs locally on SQLite.

## Running it

```
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter execute asterloop_pipeline.ipynb
```

Or open it in VS Code or JupyterLab and run all cells. It takes about 10 seconds and writes to `pipeline_data/`, which is rebuilt each time.

## Limits

It runs on one machine with SQLite. The staging layer is rebuilt in full on every run, which is fine at this size and wouldn't be at hundreds of millions of rows. There's no scheduler or alerting. The delays come from rules I wrote with randomness on top, so the numbers say something about the pipeline and nothing about real buses.

Built with AI help.
