# FitBit Activity & Health Analysis Dashboard

An interactive Power BI report over daily Fitbit activity data covering 8 May 2015 to 30 April 2016. It tracks steps, distance, calories, floors, sitting time and minutes of slow, moderate and intense activity.

## Overview

Twelve monthly CSV exports are combined into one daily activity table. The report filters by year and month, and a day-range slider narrows the view to a date window. Gauges and breakdown charts carry the daily view.

## Data

`data/CSV/` holds 12 monthly files with 360 daily rows covering 8 May 2015 to 30 April 2016. February lists one date twice, so the files contain 359 unique dates. Each row has Date, Calories, Steps, Distance, floors, Minutes_sitting, Minutes_of_slow_activity, Minutes_of_moderate_activity, Minutes_of_intense_activity and Calories_Activity.

The exports are not clean. Distance uses a decimal comma and some figures use a thousands separator, so the values need type conversion before analysis. The average across the 359 unique dates is 11.31K daily steps, and the overview compares that average with a 12K goal.

## Dashboard preview

### Overview

![FitBit overview](screenshots/Screenshot%202026-03-21%20235301.png)

### Filtered to January 2016

![January 2016 view](screenshots/Screenshot%202026-03-21%20235325.png)

### Data model view

![Data model view](screenshots/Screenshot%202026-03-21%20235351.png)

### Power Query steps

![Power Query transformation](screenshots/Screenshot%20%28124%29.png)

![Cleaned dataset](screenshots/Screenshot%20%28125%29.png)

## Getting started

1. Clone the repository.
2. Open `PowerBI/Fitbit Dashboard.pbix` in Power BI Desktop.
3. If refresh asks for the source, point it to `data/CSV/`.
4. Use the year and month slicers and the day-range slider to explore the page.

## Author

Mohamed Basem
