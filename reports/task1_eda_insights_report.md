# Task 1: EDA and Data Quality Report

**Project:** Fremont Bridge Bicycle Traffic Forecasting  
**Prepared by:** Sanjay S  
**Data Period:** January 1, 2023 – November 30, 2026  
**Total Days:** 1,430  
**Cleaned Records:** 34,316  

## 1. Dataset Overview

The Fremont Bridge dataset contains hourly bicycle crossing
counts collected in Seattle, USA. It consists of four columns:
Date, Total, West and East.

After filtering the required period, I obtained 34,320 hourly
records. The objective is to understand bicycle traffic
patterns and prepare reliable data for forecasting.

## 2. Data Quality and Missing Value Treatment

I checked the dataset for missing values, duplicate records,
duplicate timestamps, negative counts and consistency between
Total, West and East.

There were no duplicates, negative counts or inconsistencies
among complete observations. However, I identified three
major data quality issues.

### Daylight Saving Time (4 Records)

Four missing values occurred at 2:00 AM during March of
each year from 2023 to 2026.

Seattle follows Daylight Saving Time, during which the
clock moves directly from 1:59 AM to 3:00 AM.

I removed these four records because those hours did not
actually exist. Filling them would introduce artificial counts.

During the November clock change, 1:00 AM occurs twice,
but the dataset contains only one record. Due to unavailable
timezone information, I retained these records and documented
this as a dataset limitation.

### Missing Hourly Counts (11 Records)

On April 18, 2023, bicycle counts were missing from midnight
to 10:00 AM.

I used historical median imputation by selecting observations
from the same weekday and hour during the previous four weeks.

For example, a missing Tuesday 8:00 AM count was estimated
using the previous four Tuesdays at 8:00 AM.

I calculated the median separately for West and East and
recomputed Total as West + East.

The daily count increased from 1,215 observed crossings
to an estimated 2,152 crossings after imputation.

### Suspected Sensor Outage (133 Records)

From November 13 to November 18, 2026, the dataset recorded
zero crossings for 133 consecutive hours, including peak hours.

Since continuous zero traffic for more than five days is
highly unusual, I treated this as a suspected sensor outage
and applied the same historical median imputation method.

Normal zero-count observations were retained.

### Why Historical Median Imputation?

- Preserves hourly and weekly traffic patterns.
- Median is less sensitive to extreme values.
- Uses recent historical observations without future data.
- Avoids underestimating daily traffic by deleting missing hours.

| Data Quality Issue | Records | Treatment |
|---|---:|---|
| DST placeholder hours | 4 | Removed |
| Missing hourly counts | 11 | Imputed |
| Suspected sensor outage | 133 | Imputed |

After preprocessing, 34,316 hourly records remained,
with no missing values.

## 3. Key Insights

### Insight 1: Increasing Bicycle Traffic

To ensure a fair comparison, I analyzed January to November
across all four years.

| Year | Average Daily Crossings |
|---|---:|
| 2023 | 2,588.5 |
| 2024 | 2,656.7 |
| 2025 | 2,938.6 |
| 2026 | 3,589.7 |

Average daily traffic increased by 38.7% between 2023
and 2026, indicating a strong upward trend.

### Insight 2: Annual Seasonality

July recorded the highest average daily traffic of 4,062
crossings, while December recorded the lowest at 1,407.9.

July traffic was approximately 2.89 times December traffic.
The pooled monthly average decreased by 32% from November
to December, indicating strong annual seasonality.

December averages exclude 2026 because the dataset ends
in November.

### Insight 3: Weekday and Hourly Traffic Patterns

Weekdays averaged 3,160.2 daily crossings compared with
2,052.2 on weekends, approximately 54% higher.

Tuesday was the busiest day, while Sunday was the least busy.

| Traffic Period | Peak Hour | Average Crossings |
|---|---|---:|
| Weekday morning | 8:00 AM | 370.7 |
| Weekday evening | 5:00 PM | 420.9 |
| Weekend afternoon | 2:00 PM | 190.3 |

These patterns are consistent with weekday commuting and
different weekend travel behavior.

The West sidewalk contributed 52.9% of total traffic,
while the East sidewalk contributed 47.1%.

### Insight 4: Holiday Effects

Bicycle traffic was significantly lower during Christmas
and Thanksgiving.

Thanksgiving on November 26, 2026, recorded only 765 crossings.
This may affect the seasonal naive forecast for December 3,
which uses the previous week's count.

## 4. Conclusion

The analysis identified increasing bicycle traffic,
annual seasonality, weekly traffic patterns and holiday effects.

These insights suggest that the forecasting model should
capture recent growth, seasonal changes and weekday patterns.

The seasonal naive model will remain unchanged as a baseline,
while the candidate model can account for these additional
patterns.

Missing counts were handled based on their causes rather
than applying a single method to every missing value.
Imputed counts remain estimates, and the suspected sensor
outage has not been independently confirmed.

The cleaned dataset provides a foundation for forecasting
bicycle traffic from December 1 to December 7, 2026.
