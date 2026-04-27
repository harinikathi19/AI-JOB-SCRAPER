# AI Job Tracker - LLM Context File

## Project Overview

AI Job Tracker is a Python + Streamlit application that:

* Scrapes AI/ML job listings
* Stores them in a SQLite database
* Displays them via a web UI

## Tech Stack

* Python 3.11+
* Streamlit
* SQLite

## Entry Point

Run the app:

```
streamlit run src/main.py
```

## Project Structure

```
src/
  db/
    database.py        # Database logic
  scraping/
    scrape_all.py      # Scraping logic
  ui/
    pages/
      jobs.py          # Display jobs
      scraping.py      # Trigger scraping
  main.py              # Entry point
```

## Core Functions

### Database (src/db/database.py)

* init_db()
* insert_job(title, company, location, link, source)
* get_all_jobs()

### Scraper (src/scraping/scrape_all.py)

* scrape_all()

### UI

* jobs.py → displays jobs
* scraping.py → runs scraper

## Data Model

Table: jobs

Fields:

* id (int, primary key)
* title (text)
* company (text)
* location (text)
* link (text)
* source (text)

## Known Issues

* Uses dummy data
* No authentication
* No deployment setup

## Notes for LLMs

* Imports assume src as root package
* Ensure PYTHONPATH includes src if import errors occur
* Database must be initialized before inserting jobs
