# Fremont Bridge Bicycle Traffic: EDA & Data Quality Report

**Data covered:** January 1, 2023 – November 30, 2026 (1,430 days; 34,316 hourly records after cleaning)  
**Notebooks:** `notebooks/01_data_preprocessing.ipynb`, `notebooks/02_exploratory_data_analysis.ipynb`

---

## Overview

Across the cleaned January 2023 – November 2026 dataset, daily bicycle crossings averaged **2,843.3** (median **2,727.0**, range **105.0** to **6,755.0**), while hourly crossings averaged **118.5** (median **74.5**, max **951.0**). Three patterns stand out across these four years: ridership grew sharply—especially in 2025 and 2026—summer volume is nearly three times higher than winter, and weekday traffic peaks in the middle of the week with sharp morning and evening rush hours.

---

## Data Quality & Missing-Value Decisions

Filtering the raw Seattle Open Data CSV to `2023-01-01 00:00` through `2026-11-30 23:00` produced all 34,320 expected hourly timestamps with no duplicate rows, no duplicate timestamps, no negative counts, and exact agreement between `Total` and `West + East` on every non-null row. Only 15 rows (0.0437%) contained `NaN` values, alongside one multi-day stretch of zeros:

1. **Spring Forward DST hours (4 rows):** The `02:00 AM` rows on March 12, 2023, March 10, 2024, March 9, 2025, and March 8, 2026 are `NaN` because 2:00 AM does not exist in local Seattle time when clocks jump forward. Rather than filling them with zeros or inventing rides, I dropped those 4 placeholder rows so each Spring Forward day reflects its actual 23 hours.
2. **Autumn Fall Back DST limitation:** On the four Fall Back Sundays (`2023-11-05`, `2024-11-03`, `2025-11-02`, `2026-11-01`), each `01:00 AM` timestamp appears only once. Because the raw timestamps carry no timezone or DST offset, it is ambiguous whether the repeated 1:00 AM hour was merged, overwritten, or dropped in the source feed.
3. **April 18, 2023 morning outage (11 `NaN` rows):** Midnight through `10:00 AM` is missing. The 13 observed hours sum to **1,215.0** crossings, which undercounts the morning commute. I imputed `West` and `East` using the median for that same weekday and hour over the **preceding 4 weeks** and recomputed `Total = West + East`, giving an imputed daily estimate of **2,152.0** crossings.
4. **November 13–18, 2026 suspected sensor outage (133 consecutive zero-count hours):** From `2026-11-13 00:00` through `2026-11-18 12:00`, the counter recorded `0.0` every hour, including weekday rush hours (observed daily sums of `0.0` for Nov 13–17 and `1,693.0` for Nov 18). Treating this as a suspected sensor outage rather than true zero ridership, I imputed those hours with the same past-4-week `(weekday, hour)` median rule, yielding imputed daily estimates of **2,045.0–3,811.0** crossings without using any future data.

---

## Key Insights from the Data

### 1. Strong Growth in 2025 and 2026
Because 2026 ends on November 30, comparing full calendar years would be skewed. Comparing **January through November** across all four years shows steady acceleration:
- **2023:** 2,588.5 crossings/day
- **2024:** 2,656.7 crossings/day (+2.6%)
- **2025:** 2,938.6 crossings/day (+10.6%)
- **2026:** 3,589.7 crossings/day (+22.2% over 2025; **+38.7%** over 2023)

*(Note: 2026 includes the 6 imputed days in mid-November; excluding those 6 days does not change the strong upward trend.)*

### 2. Summer Peak vs. Winter Drop-Off
Monthly averages follow a clear annual cycle, rising from **January (1,742.5/day)** to a **July peak (4,062.0/day)** before dropping to a **December low (1,407.9/day)**—a **2.89x** summer-to-winter amplitude. From **November (2,069.6/day)** to **December (1,407.9/day)**, average volume falls by **32.0%**.

### 3. Mid-Week Peak, Hourly Commute Spikes & Sidewalk Split
Weekdays average **3,160.2/day** versus **2,052.2/day** on weekends (**1.54x**). Within the week, **Tuesday (3,509.5)**, **Wednesday (3,438.9)**, and **Thursday (3,348.9)** are higher than **Monday (2,798.5)** and **Friday (2,707.2)**, with **Saturday (2,183.9)** and **Sunday (1,921.1)** lowest.

At the hourly level, weekdays show two sharp commute peaks—**8:00 AM (370.7/hr)** and **5:00 PM (420.9/hr)**—while weekends form a single afternoon curve peaking at **2:00 PM (190.3/hr)**. Across all days, the busiest hours are **5:00 PM (342.3/hr)** and **8:00 AM (283.2/hr)**. The West sidewalk carries **52.9%** of total volume vs. **47.1%** on East; on weekdays at 8:00 AM, West averages **235.0** vs. **135.6** on East, whereas at 5:00 PM West averages **231.4** vs. **189.4** on East.

### 4. Holiday Drops
Observed counts drop sharply on major holidays: **Christmas Day** (`105.0` in 2023, `140.0` in 2024, `375.0` in 2025) and **Thanksgiving Thursday** (`718.0` in 2023, `631.0` in 2024, `541.0` in 2025, `765.0` in 2026).

---

## Implications for Forecasting

These findings directly shape how we build the December 1–7, 2026 forecast:
1. **Trend:** The +38.7% growth since 2023 means older years sit at a lower baseline, so a recent training window or explicit trend feature is needed to avoid underpredicting late 2026.
2. **Weekly seasonality:** Because Tue–Thu differ substantially from Mon/Fri and weekends, day-of-week structure and 7-day lags are essential.
3. **Annual seasonality:** Volume drops 32.0% from November to December on average, so the model needs multi-year annual seasonality rather than simply projecting November levels flatly.
4. **Holiday effects:** Thanksgiving 2026 (`2026-11-26`, `765.0`) falls exactly seven days before Thursday `2026-12-03`, so a naive 1-week lag must be adjusted or paired with holiday indicators.
