# FitBit Activity & Health Analysis Dashboard

An interactive Power BI report over daily Fitbit activity data for 2015 and 2016. It tracks steps, distance, calories, floors, sitting time and minutes of slow, moderate and intense activity, and compares the daily averages with fixed targets.

## Overview

Twelve monthly CSV exports are combined in Power Query and loaded as one daily activity table. A small Key Measures table holds the target values for calories, steps and floors, so gauge charts can show actual against goal without hard-coding numbers in the visuals.

Slicers filter by year and month, and a day-range slider narrows the view to a date window. Gauges and breakdown charts carry the daily view.

## Dashboard preview

### Overview

![FitBit overview](screenshots/Screenshot%202026-03-21%20235301.png)

### Filtered to January 2016

![January 2016 view](screenshots/Screenshot%202026-03-21%20235325.png)

### Data model

![DAX measures and model](screenshots/Screenshot%202026-03-21%20235351.png)

### Power Query steps

![Power Query transformation](screenshots/Screenshot%20%28124%29.png)

![Cleaned dataset](screenshots/Screenshot%20%28125%29.png)

## Data

`data/CSV/` holds 12 monthly files, 360 daily rows in total, covering 8 May 2015 to 30 April 2016. February contains one date twice, so the model loads 359 rows after removing duplicates. Each row has Date, Calories, Steps, Distance, floors, Minutes_sitting, Minutes_of_slow_activity, Minutes_of_moderate_activity, Minutes_of_intense_activity and Calories_Activity.

The exports are not clean. Distance uses a decimal comma and some figures use a thousands separator, so the Power Query steps standardize types, rename columns and remove duplicates before load.

## Model and measures

- `FitBit` is the only fact table, one row per date.
- `Key_Measure` is a measure table holding the gauge bounds and the calorie, step and floor targets.
- The measures hold fixed gauge bounds (minimum and maximum calories, maximum steps), the calorie, step and floor targets, and a total activity minutes sum. The averages shown on the page are implicit aggregations over the date table.
- Gauges compare daily averages with the targets. The overview shows 11.31K average daily steps against a 12K goal.

## Getting started

1. Clone the repository.
2. Open [`PowerBI/Fitbit Dashboard.pbix`](PowerBI/Fitbit%20Dashboard.pbix) in Power BI Desktop.
3. If refresh asks for the source, point the Power Query queries at `data/CSV/`.
4. Use the year and month slicers and the day-range slider to explore the page.

## Author

Mohamed Basem
