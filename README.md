# IMDb Top 250 — ETL Pipeline

A Python ETL (Extract, Transform, Load) pipeline that scrapes IMDb's Top 250 movies chart, cleans and enriches the data, and loads it into a SQL database for analysis.

## What it does

1. **Extract** — scrapes the IMDb Top 250 chart: basic movie info (title, rating, genres, budget, box office, etc.) plus full cast & crew for every movie.
2. **Transform** — cleans the raw scraped data and derives new features (release year, normalized revenue, encoded categories, integrated cast/crew).
3. **Load** — writes the cleaned data into a SQL database (MySQL or SQLite) and runs analytical queries against it.

## Tech stack

- **Scraping:** `requests` + `BeautifulSoup`, with an optional `Selenium` fallback for JavaScript-heavy pages / bot-detection avoidance
- **Data processing:** `pandas`, `numpy`
- **Database:** `SQLAlchemy` (MySQL via `pymysql`, or SQLite for local testing with no server required)

## Setup

### 1. Clone the repo and install dependencies

```bash
git clone <your-repo-url>
cd <your-repo>
pip install -r requirements.txt
```

### 2. (Optional) Selenium / Chrome setup

Only needed if you set `SCRAPE_METHOD = "selenium"` in the notebook. You'll need:
- Google Chrome installed
- A matching [chromedriver](https://chromedriver.chromium.org/downloads) on your `PATH`

If you just use `SCRAPE_METHOD = "requests"` (the default), no browser setup is required.

### 3. (Optional) MySQL setup

By default, the notebook loads data into a local **SQLite** file (`Eng_Assignment.db`) — nothing to install, it just works.

To use a real MySQL database instead:
1. Have a MySQL server running locally or remotely.
2. In the notebook's Task 3 section, set:
   ```python
   USE_MYSQL = True
   MYSQL_USER = "your_username"
   MYSQL_PASSWORD = "your_password"
   MYSQL_HOST = "localhost"
   ```
3. Run the cells — the database `Eng_Assignment` and its tables will be created automatically.

## Running the notebook

Open `IMDb_Top250_ETL_Pipeline.ipynb` in Jupyter and run the cells top to bottom.

- **`NUM_MOVIES`** — how many movies to scrape (default: 250, the full chart).
- **`SCRAPE_LIVE`** — `True` to scrape IMDb live, `False` to reload previously-saved CSVs instead (useful for iterating on the cleaning/transform/load steps without re-scraping).
- **`SCRAPE_METHOD`** — `"requests"` (fast) or `"selenium"` (slower, more resistant to bot-detection).

**Note on timing:** scraping all 250 movies makes ~500 HTTP requests (movie page + full-credits page each). Expect **10–20 minutes** with `requests`, or **30–60+ minutes** with `Selenium`.

**Note on IMDb markup:** IMDb changes its page structure periodically. If a scraper stops finding data, run `fetch_soup(url, debug=True)` — it prints diagnostics and saves the raw HTML to `debug_last_page.html` so you can inspect what changed.

## Output files

Running the full pipeline produces:
- `Movies_info.csv` / `Movies_info_clean.csv` — raw and cleaned movie info
- `full_cast_and_crew.csv` / `full_cast_and_crew_clean.csv` — raw and cleaned cast & crew data
- `integrated_dataframe.csv` — the final joined dataset (movies + cast/crew)
- `Eng_Assignment.db` — SQLite database (if `USE_MYSQL = False`)
- `debug_last_page.html` — last fetched page's raw HTML (only when `debug=True` is used)

## Project structure

```
.
├── IMDb_Top250_ETL_Pipeline.ipynb   # main notebook: extract, transform, load
├── requirements.txt                  # Python dependencies
├── README.md
└── .gitignore
```
