# Delhi Air Quality Dashboard

An interactive Power BI dashboard that analyses air quality readings from 14 monitoring stations across Delhi, to show where pollution is worst and what drives it.

## Overview

- **Data:** about 2.9 million readings, 14 stations, March 2000 to November 2024
- **Tool:** Microsoft Power BI (Power Query for cleaning, DAX for measures and calculated columns)
- **File:** `Delhi_AQI_Dashboard.pbix`

## Dashboard pages

| Page | What it shows |
|---|---|
| Introduction | Project overview and navigation |
| AQI Overview | KPIs, AQI category breakdown, station map, yearly trend, station comparison |
| Weather | How temperature, humidity, pressure and wind relate to AQI and pollutants |
| Pollutants | PM2.5, PM10, NO2, SO2, O3 and CO compared station by station |
| Data Insights | Key findings in one place |

## Data

The dataset has one table with these fields:

- **Location and time:** Location, Station, Date/Time
- **Weather:** temperature, humidity, pressure, wind speed, wind direction
- **Pollutants:** PM2.5, PM10, NO2, SO2, O3, CO
- **AQI**

The raw CSV is not included in this repository because of its size.

### Data preparation (Power Query)

- Set column data types
- Removed duplicate rows (by station and timestamp)
- Renamed columns for clarity
- Added `Map_Location` for the map visual

### Calculated columns and measures (DAX)

- `AQI Status`: Indian AQI bands (Good to Severe and Beyond Severe)
- `Wind Speed Category`: Calm, Light, Moderate
- `Wind Direction Sector`: 8 compass sectors
- `Season`: Winter, Spring, Summer, Monsoon, Post-Monsoon
- Measures: Average, Maximum, Minimum and Median AQI, Average PM2.5, Average PM10, Total Stations

## Key findings

- Average AQI is about **285** (median about 243). About **73%** of readings are Poor or worse.
- All 14 stations average in the Poor or Very Poor range. **Anand Vihar and Wazirpur** are the worst (about 381); **Parparganj and Pusa** are the cleanest (about 221).
- Average PM2.5 is about **4x** the CPCB 24-hour limit (60 ug/m3) and PM10 about **2.5x** (100 ug/m3).
- AQI is highest in calm air: **297** (Calm), 271 (Light), 230 (Moderate).
- PM10 (correlation 0.98) and PM2.5 (0.75) are the strongest drivers of AQI.
- AQI fell from about 403 in 2004 to about 198 in 2020, then rose again to about 253 in 2024.

## Limitations

- The dataset shows almost no seasonal pattern (every season averages 283 to 286), which differs from real-world Delhi. It may be processed or synthetic data.
- 8 of 14 stations report higher average PM2.5 than PM10, which should not happen physically and points to a data or sensor issue.
- Station coverage is uneven (for example, Satyawati College stops reporting in 2018).
- Station-level scatter plots use only 14 points, so they are hints, not proof. Correlation does not mean causation.

## How to open

1. Download `Delhi_AQI_Dashboard.pbix`
2. Open it in Power BI Desktop (free for Windows)
3. If it asks for the data source, point it to your copy of the CSV (Home > Transform data > Data source settings)
