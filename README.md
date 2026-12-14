# Asterloop pipeline

Small ETL demo in one notebook. Fake bus and truck trip data goes through ingest, validation, a SQL transform and an incremental load. Each cell prints what it did.

Fake company, fake data. Built with AI help.

## Steps

| Cell | What it does | Cloud version |
|---|---|---|
| 1. Setup | folders, fresh start | Key Vault, Data Lake |
| 2. Fake sources | drops 3 messy files (CSV, CSV, JSON) | upstream systems |
| 3. Ingest | reads raw files as-is | Data Factory copy |
| 4. Validate | dedupes, quarantines bad rows with a reason | Databricks / dbt tests |
| 5. Transform | SQL joins, delay, status | Databricks SQL / Synapse |
| 6. Load | upsert, only new or changed rows | MERGE into Delta |
| 7. Output | route summary + CSV export | Power BI |

## Run it

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter execute asterloop_pipeline.ipynb
```

Or open it in VS Code and Run All. Takes a few seconds and writes to `./pipeline_data/`.

## Not covered

- Scheduling (Data Factory triggers, Airflow)
- Real cloud services. Local files and SQLite stand in.
- Big data. Spark would replace pandas at scale.
