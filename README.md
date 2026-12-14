# Fremont Bridge Bicycle Forecasting

Analysis and 7-day forecasting of hourly bicycle crossings on Seattle's Fremont Bridge from January 1, 2023 through November 30, 2026.

## What's in this repo

- `data/raw/fremont_bridge.csv` — Raw hourly counts downloaded from Seattle Open Data.
- `data/processed/fremont_hourly_clean.csv` — Cleaned hourly dataset created by Notebook 01.
- `notebooks/01_data_preprocessing.ipynb` — Loads the raw CSV, filters to 2023–Nov 2026, handles DST and sensor outages, and saves the clean data.
- `notebooks/02_exploratory_data_analysis.ipynb` — Explores daily/hourly patterns, seasonality, year-over-year growth, and West vs. East sidewalk traffic.
- `notebooks/03_time_series_forecasting.ipynb` — Aggregates `Total` to daily counts, tests Seasonal Naive against Ridge and LightGBM across 26 rolling 7-day folds, and forecasts Dec 1–7, 2026 (plus an optional hourly breakdown).
- `reports/` — Written notes (`task1_eda_insights_report.md`, `task2_forecasting_technical_report.md`) and the final forecast CSVs (`forecast_daily_dec01_07.csv`, `forecast_hourly_dec01_07.csv`).

## How to run

Install the required packages:

```bash
pip install -r requirements.txt
```

Then run the three notebooks in order (`01` -> `02` -> `03`).

## Main takeaways

- **Data cleaning:** Dropped the 4 non-existent `02:00 AM` Spring Forward DST rows and filled 144 outage hours (`2023-04-18` and `2026-11-13`–`18`) using past 4-week medians for the same weekday and hour.
- **EDA:** Jan–Nov daily traffic grew 39.2% from 2023 (`2,589.8`/day) to 2026 (`3,604.2`/day), with summer volume nearly 3x higher than winter and clear weekday commute peaks at 8 AM and 5 PM.
- **Forecasting (Dec 1–7, 2026):** Using a trailing 24-month window with a 50/50 Ridge + LightGBM ensemble cut 26-fold backtest MAE from `744.1` (Seasonal Naive `t - 7d`) down to `541.7` (a 27.2% improvement).
