# Traffic Volume & Peak-Hour Analysis (Metro Interstate I-94)

## Business Problem

A transportation operations team needs to understand how hourly vehicular traffic volume varies across time of day, weekdays vs. weekends, public holidays, and weather conditions. By identifying recurring peak congestion windows and low-traffic periods, this analysis provides an empirical foundation for operational scheduling, incident response readiness, and road maintenance planning.

## Dataset & Source

- **Dataset:** UCI Machine Learning Repository — _Metro Interstate Traffic Volume_
- **Official UCI Page:** https://archive.ics.uci.edu/dataset/492/metro+interstate+traffic+volume
- **DOI:** `10.24432/C5X60B`
- **Coverage & Dimensions:** **48,204** hourly observations across **9** variables covering **2012–2018** from a monitoring station on westbound Interstate 94 (I-94) in the Minneapolis–St. Paul metropolitan area, Minnesota, USA.

## License & Attribution

- **Creator / Donor:** John Hogue (2019)
- **License:** Creative Commons Attribution 4.0 International (**CC BY 4.0**) — Sharing and adaptation are permitted for any purpose with appropriate attribution.

## Tools Used

- **Microsoft Excel 2019:** Data cleaning, feature engineering (`hour`, `day type`), Excel Tables, PivotTables, PivotCharts, KPI summary cards, and interactive Slicers.

## Data Cleaning & Feature Engineering Process

1. **Inspection & Standardization:** Verified all **48,204** records across the 9 original columns (`holiday`, `temp`, `rain_1h`, `snow_1h`, `clouds_all`, `weather_main`, `weather_description`, `date_time`, `traffic_volume`), ensuring consistent text labels (such as `None` for non-holidays) and clean numeric formatting.
2. **Timestamp Parsing (`date_time`):** Extracted temporal attributes needed for operational grouping, including the integer hour of the day (`0`–`23`) and day-of-week classification (`Weekday` vs. `Weekend`).
3. **Structured Excel Table:** Converted the cleaned dataset into a structured Excel Table to ensure dynamic range references across all PivotTables and KPI formulas.

## Formulas & PivotTables Used

- **KPI Summary Cards:**
  - **Total Records:** `=COUNTA(Table[traffic_volume])` → **48,204**
  - **Average Traffic:** `=AVERAGE(Table[traffic_volume])` → **3,259.82** (`3259.818355`)
  - **Maximum Traffic:** `=MAX(Table[traffic_volume])` → **7,280**
- **Helper Column Formulas (Conceptual Excel 2019 Logic):**
  - **Hour Extraction:** `=HOUR([@[date_time]])`
  - **Day Type Classification:** `=IF(WEEKDAY([@[date_time]], 2) >= 6, "Weekend", "Weekday")`
- **PivotTables & PivotCharts:**
  - **Traffic by Hour:** Rows = `hour` (`0`–`23`); Values = `Average of traffic_volume` and `Max. of traffic_volume` (visualized as a dual-series Line Chart).
  - **Weekday vs Weekend:** Rows = `day type` (`Weekday`, `Weekend`); Values = `Average of traffic_volume` (visualized as a Clustered Column Chart).
  - **Traffic by Weather:** Rows = `weather_main`; Values = `Count of weather_main` and `Average of traffic_volume` (visualized as a Clustered Bar Chart).
- **Interactive Slicers:** Connected `holiday`, `weather_main`, and `day type` slicers across the PivotTables for dynamic slice-and-dice exploration.

## Dashboard Screenshot

- **Excel Dashboard Overview:** `traffic-volume-and-peak-hour-analysis-dashboard.png` (_KPI Cards, Hourly Average & Max Line Chart, Weekday vs. Weekend Column Chart, Weather Bar Chart & Interactive Slicers_)
  ![traffic-volume-and-peak-hour-analysis-dashboard](/screenshots/traffic-volume-and-peak-hour-analysis-dashboard.png)

## Validated Insights

1. **Peak & Off-Peak Hours:** Average traffic peaks during the afternoon/evening commute at **Hour 16** (~5,660 vehicles/hour) and **Hour 17** (~5,310), with a secondary morning peak at **Hour 7** (~4,740 avg; **7,280** single-hour max). Volume is lowest overnight between **Hours 1 and 4** (~370–520 vehicles/hour).
2. **Weekday vs. Weekend Contrast:** Average traffic on **Weekdays** (~3,530 vehicles/hour) is roughly **37% higher** (~950 vehicles/hour more) than on **Weekends** (~2,580 vehicles/hour).
3. **Holiday vs. Regular Days:** Regular non-holiday periods (`None`) drive the high weekday commuter baseline (~3,259.82 overall average), whereas named public holidays can be isolated via the `holiday` slicer to evaluate lower-congestion holiday traffic patterns.
4. **Weather Condition Patterns:** `Clouds` (~15,160 records; ~3,620 avg) and `Clear` (~13,390 records; ~3,060 avg) dominate observations. Lower average volumes appear under `Fog` (~2,700) and `Squall` (~2,060, very small sample), though weather differences reflect descriptive associations rather than direct causation.
5. **Operational Focus Windows:** Operations teams should prioritize **Hours 6–9** and **Hours 15–18** on **Weekdays** for active congestion management, while scheduling routine maintenance during the **Hours 1–4** overnight trough.

## Analytical Limitations

- **Single-Location Scope:** Data is recorded from a single monitoring station on westbound **I-94** in **Minneapolis–St. Paul, USA**, and should not be generalized to other highways, directions, cities, or countries.
- **No Causal Inference:** Correlations between weather categories and traffic volume do not prove cause and effect, as weather occurrences overlap with specific hours of the day and seasons.
- **Imbalanced Weather Sample Sizes:** Rare conditions such as `Squall` and `Smoke` contain very few records, making their mean traffic figures less statistically stable than `Clouds` or `Clear`.
- **Descriptive Analysis Only:** The workbook summarizes historical observations (2012–2018) and does not serve as a predictive traffic forecasting model.
