# Fremont Bridge Daily Forecasting: Technical Report

**Forecast window:** December 1 – December 7, 2026  
**Features allowed:** `Date` and `Total` crossings only (no `West`/`East` columns, no post-November 2026 data)  
**Notebook:** `notebooks/03_time_series_forecasting.ipynb`

---

## Approach & Leakage Controls

Starting from the cleaned hourly data in Notebook 01, I kept only `Date` and `Total` and summed hourly counts into **1,430 daily totals** (`2023-01-01` through `2026-11-30`).

For a 7-day forecast starting after `2026-11-30`, all weekly lags (`lag_7`, `lag_14`, `lag_21`, `lag_28`, and `lag_364` for the same weekday a year earlier) as well as the 28-day rolling mean at `t - 7` are already observed by the forecast origin. That lets us predict all seven days directly without feeding noisy multi-step predictions back into lags.

To capture both calendar structure and the Thanksgiving distortion noted in EDA, I included:
- Day-of-week dummy variables (`Mon`–`Sun`)
- Three pairs of annual Fourier terms (`sin`/`cos` of day-of-year) to model the smooth summer-to-winter curve
- A linear time index for the multi-year upward trend
- US federal holiday indicators, plus a **holiday-adjusted 7-day lag** (`lag_7_hol_adj`) that falls back to `lag_14` whenever `t - 7` was a holiday

---

## Evaluation Metrics & Training Window

### Why MAE, RMSE, WAPE, and MASE?
- **MAE** is the main metric because it tells us directly how many daily crossings off we are on average, without letting one rainy day dominate.
- **RMSE** is tracked alongside MAE to catch large misses on busy Tue–Thu commuter days.
- **WAPE** ($\sum |y - \hat{y}| / \sum y$) gives a percentage error that stays stable on low-volume winter or holiday days where standard MAPE blows up.
- **MASE** compares our MAE directly against the **Seasonal Naive (`t - 7d`)** baseline (where MASE = `1.00`).

### Backtest Results (26 Biweekly 7-Day Folds, Nov 2025 – Nov 2026)
Because ridership grew +39% between 2023 and 2026, I tested three training windows on 26 rolling 7-day validation folds:

| Training Window | Model | MAE | RMSE | WAPE | MASE |
| :--- | :--- | :---: | :---: | :---: | :---: |
| All Windows | Seasonal Naive (`t - 7d`) | 744.1 | 1,000.8 | 21.21% | 1.00 |
| Expanding (`2023+`) | Ridge (`log1p`) | 585.2 | 801.6 | 16.68% | 0.79 |
| Expanding (`2023+`) | LightGBM | 563.3 | 758.4 | 16.05% | 0.76 |
| Expanding (`2023+`) | Ensemble (50/50) | 546.2 | 737.0 | 15.57% | 0.73 |
| **Trailing 24m (730d)** | Ridge (`log1p`) | 576.6 | 803.4 | 16.43% | 0.77 |
| **Trailing 24m (730d)** | LightGBM | 557.0 | 751.4 | 15.87% | 0.75 |
| **Trailing 24m (730d)** | **Ensemble (50/50)** | **541.7** | **739.3** | **15.44%** | **0.73** |
| Trailing 12m (365d) | Ensemble (50/50) | 571.3 | 766.1 | 16.28% | 0.77 |

**Model & Window Choice:** The **Trailing 24-month window** with a **50/50 Ridge + LightGBM Ensemble** performed best (**541.7 MAE**, a **27.2% reduction** over Seasonal Naive). A 12-month window (`571.3` MAE) doesn't have enough winter history to anchor the annual cycle and `lag_364`, while expanding all the way back to 2023 (`546.2` MAE) pulls predictions down toward older, lower ridership levels. Blending `log1p` Ridge (smooth trend and seasonality) with LightGBM (non-linear holiday and lag interactions) beat every single model on its own.

---

## Daily Forecast: December 1 – December 7, 2026

Refitting the Trailing-24m Ensemble on all data through `2026-11-30` gives the following 7-day forecast (saved in `reports/forecast_daily_dec01_07.csv`), with 80% intervals taken from the 10th and 90th percentiles of the backtest residuals:

| Date | Day | Seasonal Naive (`t-7d`) | Ridge | LightGBM | **Ensemble** | 80% Interval |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| `2026-12-01` | Tuesday | 2,417.0 | 2,758.9 | 2,957.4 | **2,858.1** | `[2,219.9, 3,717.6]` |
| `2026-12-02` | Wednesday | 1,577.0 | 2,558.5 | 2,541.9 | **2,550.2** | `[1,912.0, 3,409.6]` |
| `2026-12-03` | Thursday | 765.0 | 2,489.1 | 2,532.9 | **2,511.0** | `[1,872.8, 3,370.4]` |
| `2026-12-04` | Friday | 1,047.0 | 2,097.1 | 1,778.7 | **1,937.9** | `[1,299.7, 2,797.3]` |
| `2026-12-05` | Saturday | 1,987.0 | 1,625.9 | 1,795.4 | **1,710.7** | `[1,072.4, 2,570.1]` |
| `2026-12-06` | Sunday | 1,202.0 | 1,379.8 | 1,091.6 | **1,235.7** | `[597.5, 2,095.1]` |
| `2026-12-07` | Monday | 1,777.0 | 2,276.2 | 2,172.0 | **2,224.1** | `[1,585.9, 3,083.6]` |
| **Total** | — | **10,772.0** | **15,185.5** | **14,869.9** | **15,027.7** | — |

As expected, Seasonal Naive collapses on Thursday (`765`) and Friday (`1,047`) because the prior week was Thanksgiving. The Ensemble avoids that dip and projects **15,027.7** total crossings for the week.

---

## Optional: Hourly Forecast

To produce the 168 hourly forecasts in `reports/forecast_hourly_dec01_07.csv`, I computed normalized 24-hour shares separately for **Weekdays** and **Weekends** using recent late-autumn `Total` counts (`2026-10-15`–`2026-11-30`), then multiplied each day's Ensemble forecast by the matching hourly profile. This keeps the daily totals consistent while preserving the 8 AM / 5 PM weekday commute peaks and 2 PM weekend peak.
