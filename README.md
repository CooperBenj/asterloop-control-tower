Asterloop

Asterloop is a made up shuttle company that flies people around the solar system: Earth orbit, the Moon, Mars, Ceres, Europa and Titan.

This repo is its data pipeline in one Jupyter notebook, using Python, pandas and SQLite. It goes through the data engineering lifecycle in order: generation, storage, ingestion, transformation and serving. It's meant to be easy to read and run, so it works as a learning notebook too.

It fakes three source systems: a booking system that drops a CSV every day, a flight tracker API you page through, and a small fleet database. It loads each file once, picks up only new days from the API, cleans everything with SQL, sets bad rows aside with a reason, runs a few checks, and writes a route summary to CSV. Every run gets logged.

The fake data has problems on purpose: duplicate rows, a column that gets renamed partway through the month, flights with no ship, more passengers than seats, duplicate tracker events, missing arrivals, and a solar storm that wrecks the Mars schedule for a day.

To run it:

python -m venv .venv

source .venv/bin/activate

pip install -r requirements.txt

jupyter execute asterloop_pipeline.ipynb

Or open it in VS Code or JupyterLab and run all cells. It takes a few seconds and writes everything to the pipeline_data folder, which gets rebuilt each time.

Running it twice in a row loads nothing new the second time. Running it the next morning loads only the new day. If a run breaks halfway, what finished stays loaded and the next run picks up from there. There are a few things to try at the end of the notebook.

It's one machine, SQLite and local folders, and nothing is scheduled. The data is random with a few rules on top, so the numbers say something about the pipeline and nothing about real space travel.

Built with AI help.
