# Welcome to the game_of_thrones_task wiki!
The project was created as a task for interview with Surfshark.

## Initialization:
* Install all python libraries needed for the task: GCP client libraries for Python, pandas and requests libraries (unfortunately, I had troubles with setting virtual environment in Python on my Ubuntu so I couldn't generate REQUIREMENTS.txt file.)
* Edit file `config.py` and provide project and dataset names in BigQuery where tables will be created
* Run the `gcp.py` script - it will create 3 tables: characters, houses and books in specified project/dataset
* The script will always truncate data in tables if exists - we can change it to MERGE in future.

## Usage:
* The main script is `extract.py`. Running it will ingest data for the 3 tables to BigQuery (with pagination of 50 pages a time)
* You can configure the script to run in CRON periodically or create an Apache Airflow DAG (didn't have time to play with it)

## Querying data:
* Example queries are in queries.sql file
* I created 2 views: houses_details and books_details
