# NOAA Lightning Strikes: Exploratory Data Analysis

Exploratory analysis of **3.4 million** daily lightning-strike records from the U.S. National Oceanic and Atmospheric Administration (NOAA) for 2018, using pandas and matplotlib.

Part of the **Google Advanced Data Analytics Professional Certificate**, course 2: *Go Beyond the Numbers: Translate Data into Insights*. The course is self-paced, so this repo grows module by module (see [Roadmap](#roadmap)).

## Key findings so far

| Question | Answer |
|---|---|
| How many strikes were recorded in 2018? | **44.6 million** across 3,401,012 grid-cell-days |
| Which month had the most strikes? | **August**: 15.5M strikes, about **35%** of the year |
| How seasonal is lightning? | **May–August** account for about **77%** of all strikes |
| What was the single busiest day? | **29 Aug 2018**, with 1,070,457 strikes. All 10 busiest days fall between 15 and 31 August. |
| How skewed are per-cell counts? | The median is 4 strikes per grid cell per day, but the mean is 13.1 and the max is 2,211, so counts are heavily right-skewed. |

![Total lightning strikes per month, 2018](images/monthly_strikes.png)

## Dataset

| Column | Type | Description |
|---|---|---|
| `date` | date | Day of observation (converted from string to `datetime64`) |
| `number_of_strikes` | int | Strikes recorded in that grid cell on that day |
| `center_point_geom` | WKT point | Center of the 0.1° grid cell, e.g. `POINT(-75 27)` (longitude, latitude) |

- **Source:** NOAA lightning data, as distributed in the Google Advanced Data Analytics course. The underlying data is also public on [BigQuery](https://console.cloud.google.com/marketplace/product/noaa-public/lightning) (`bigquery-public-data.noaa_lightning`).
- `Dataset/eda_using_basic_data_functions_in_python_dataset1.csv` (2018, about 32 MB) is included in this repo.
- `dataset2` (about 148 MB) is **not** committed, because GitHub rejects files over 100 MB. Download it from the course materials and place it in `Dataset/` if a later module needs it.

## What the notebook does

[`EDA.ipynb`](EDA.ipynb) works through the core EDA steps from the course:

1. **Discovering:** `head`, `info`, `shape`, `describe` and `sample` to learn the size, types and distribution of the data.
2. **Structuring:** converts `date` to `datetime`, sorts chronologically, and derives `month` and a three-letter `month_name`.
3. **Aggregating:** uses `groupby` and `sum` to rank the busiest days and months.
4. **Visualizing:** draws a bar chart of total strikes per month in calendar order.

## Run it yourself

```bash
git clone https://github.com/Gowthamch9/NOAA-Lightning-Strikes-EDA.git
cd NOAA-Lightning-Strikes-EDA
pip install pandas numpy matplotlib jupyter
jupyter notebook EDA.ipynb
```

> The data path in the notebook should be relative (`Dataset/eda_using_basic_data_functions_in_python_dataset1.csv`) so it runs on any machine.

## Roadmap

- [x] Module 1: Discovering and structuring (basic data functions, monthly and daily aggregation)
- [ ] Joining 2018 with earlier years and comparing year over year
- [ ] Handling missing data and outliers
- [ ] Geospatial view of strike density by `center_point_geom`
- [ ] Summary of insights for a non-technical audience

## Tools

Python · pandas · NumPy · matplotlib · Jupyter

---
*Author: [Gowtham Venkat Eathamokkala](https://github.com/Gowthamch9), PhD student in Information Science, University of North Texas*
