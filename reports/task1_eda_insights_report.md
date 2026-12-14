# Fremont Bridge Bicycle Traffic: EDA & Data Quality Notes

**Data covered:** January 1, 2023 – November 30, 2026 (1,430 days; 34,316 hourly records after cleaning)  
**Notebooks:** `notebooks/01_data_preprocessing.ipynb`, `notebooks/02_exploratory_data_analysis.ipynb`

---

## Overview

Between January 2023 and November 2026, an average of **2,846.8** cyclists crossed the Fremont Bridge each day (median **2,731.5**), ranging from a quiet **105** on Christmas Day 2023 to **6,755** on July 6, 2026. Looking across these four years, three patterns stand out right away: ridership has grown sharply—especially in 2026—summer volume is nearly three times higher than winter, and weekday traffic is still heavily driven by mid-week commuters.

---

## Data Quality & Missing-Value Decisions

After filtering the raw Seattle Open Data CSV to `2023-01-01 00:00` through `2026-11-30 23:00`, the hourly grid had all 34,320 expected timestamps with no duplicate rows, no negative counts, and exact agreement between `Total` and `West + East` on every valid row. Only 15 rows (0.044%) contained `NaN` values, plus one multi-day zero-count outage:

1. **Spring Forward DST hours (4 rows):** The `02:00 AM` rows on March 12, 2023, March 10, 2024, March 9, 2025, and March 8, 2026 are `NaN` because 2:00 AM does not exist in local Seattle time when clocks jump forward. Rather than filling them with zeros or inventing rides, I dropped those 4 placeholder rows so each Spring Forward day reflects its actual 23 hours.
2. **April 18, 2023 morning outage (11 rows):** Midnight through `10:00 AM` is missing. Simply summing the remaining hours would undercount the morning commute (`1,215` vs. a normal Tuesday), so I imputed `West` and `East` using the median for that same weekday and hour over the **preceding 4 weeks** and recomputed `Total = West + East`. That brought April 18 up to **2,152** crossings.
3. **November 13–18, 2026 zero-count outage (133 consecutive hours):** From midnight on Nov 13 through noon on Nov 18, the counter logged `0` every single hour—even during weekday rush hours. Since a 5.5-day stretch of zero cyclists is clearly a sensor outage rather than real behavior, and because it sits right before our December forecast window, I imputed those hours using the same past-4-week `(weekday, hour)` median rule. This restored the affected days to **2,045–3,811** crossings without leaking any future data.

---

## Key Insights from the Data

### 1. Strong Growth in 2025 and 2026
Because 2026 stops at November 30, comparing full calendar years would be misleading. Comparing **January through November** across all four years shows a clear upward shift:
- **2023:** 2,589.8 crossings/day
- **2024:** 2,656.7 crossings/day (+2.6%)
- **2025:** 2,938.6 crossings/day (+10.6%)
- **2026:** 3,604.2 crossings/day (+22.6% over 2025, and **+39.2%** over 2023)

This matters directly for forecasting: a model that weights 2023 heavily without accounting for recent growth will likely underpredict late 2026.

### 2. Summer Peak vs. Winter Drop-Off
Ridership follows a smooth annual weather cycle, peaking in **July (4,062.0/day)** and bottoming out in **December (1,407.9/day)**—a **2.89x** difference. Even from **November (2,072.8/day)** to **December (1,407.9/day)**, average volume drops by roughly **32%**, which means any model forecasting early December needs to capture seasonal cooling rather than just carrying November levels forward.

### 3. Mid-Week Commuter Peak & Sidewalk Split
Weekdays average **3,164.0/day** compared to **2,055.2/day** on weekends (**1.54x**). Within the workweek, **Tuesday (3,512.7)**, **Wednesday (3,441.5)**, and **Thursday (3,348.9)** are noticeably busier than **Monday (2,798.7)** and **Friday (2,713.4)**, reflecting hybrid office schedules.

At the hourly level, weekdays have two sharp commute spikes—**8:00 AM (370.6/hr)** and **5:00 PM (420.6/hr)**—while weekends form a single afternoon curve peaking around **2:00 PM (190.1/hr)**. Across all hours, the West sidewalk carries **52.9%** of traffic and dominates the morning commute (`234.9` vs. `135.6` East at 8:00 AM), whereas evening traffic is split more evenly.

### 4. Holiday Drops and the Thanksgiving Trap
Major holidays cause steep one-day dips, especially **Christmas Day** (`105`–`375`) and **Thanksgiving Thursday** (`541`–`765`). In 2026, Thanksgiving fell on **November 26** (`765` crossings)—exactly seven days before **December 3**. A naive same-weekday-last-week forecast would carry that `765` directly into Thursday, December 3, unless holidays are handled explicitly.
