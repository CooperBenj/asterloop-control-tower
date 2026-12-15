# Asterloop

Asterloop is a made-up shuttle company that flies people around the solar system: Earth orbit, the Moon, Mars, Ceres, Europa and Titan.

This repo is its data pipeline, in one Jupyter notebook. It walks through the data engineering lifecycle (generation, ingestion, storage, transformation, serving) with Python, pandas and SQLite. It's meant to be easy to read and easy to run, so it works as a learning notebook too.

## What it does

1. **Generation**: fakes three source systems. A booking system that drops a CSV every day, a flight tracker API you page through, and a small fleet database.
2. **Storage**: keeps an untouched copy of everything it loads in `lake/`, and the tables in `warehouse.db`.
3. **Ingestion**: loads each file once, picks up only new days from the API using a saved bookmark, and copies the fleet table whole.
4. **Transformation**: SQL that cleans the data, sets bad rows aside with a reason, works out delays, and sums it all up by route.
5. **Serving**: writes the summaries to CSV for the people who asked.

A few checks run every time, and nothing gets served if one fails. Every run is logged.

The fake data has problems on purpose: duplicate rows, a column that gets renamed partway through the month, flights with no ship, more passengers than seats, duplicate tracker events, missing arrivals, and a solar storm that wrecks the Mars schedule for a day.

## Run it

```
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter execute asterloop_pipeline.ipynb
```

Or open it in VS Code or JupyterLab and run all cells. It takes a few seconds and writes everything to `pipeline_data/`, which gets rebuilt each time.

## What it shows

- Running the pipeline twice in a row loads nothing new the second time.
- Running it the next morning loads only the new day.
- If a run breaks halfway, what finished stays loaded and the next run picks up from there.
- The renamed column gets mapped back. Take the mapping out and the run stops with a clear error instead of loading junk.

There's a "things to try" list at the end of the notebook if you want to poke at it.

## Limits

It's one machine, SQLite and local folders. Nothing's scheduled; you call the pipeline yourself. The data is random with a few rules on top, so the numbers say something about the pipeline and nothing about real space travel.

Built with AI help.
