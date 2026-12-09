# NYC Yellow Taxi, January 2024

Final project of *Programming for Data Science* (ESILV). We follow the Knowledge Discovery in Databases (KDD) process to extract information from a multidimensional dataset and show it in a Dash dashboard.

## Team

- SANTENAC Noham
- FOURNEL Valentin
- WANE Ismael
- IBRAHIM Cyril

## Dataset

- **NYC TLC Yellow Taxi Trip Records, January 2024** (`data/yellow_tripdata_2024-01.parquet`, about 3 million trips).
- **Taxi Zone Lookup Table** (`data/taxi_zone_lookup.csv`, 265 zones grouped in boroughs).
- Source: https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page

Dimensions: temporal (pickup and dropoff time), spatial (pickup and dropoff zone) and analytical (distance, fare, tip, passengers, payment type).

## Content of the repository

| File | Description |
|---|---|
| `SANTENAC_FOURNEL_WANE_IBRAHIM_notebook.ipynb` | the full analysis: functions, the four queries, dashboard, `main()` |
| `SANTENAC_FOURNEL_WANE_IBRAHIM_dashboard.html` | static export of the dashboard (evidence that it works) |
| `data/` | the two data files |
| `requirements.txt` | Python libraries |

## The four queries

1. **Grouping**: trips, average fare and duration by pickup hour and by pickup borough.
2. **Frequent pattern mining**: Apriori and association rules (support, confidence, lift) on discretised trip characteristics.
3. **Temporal**: forecast of the hourly demand (seasonal naive, mean of the last 2 weeks, Holt-Winters 24h and 168h), tested on the last 7 days.
4. **Spatial**: K-Means clustering of the pickup zones (choice of k with the silhouette score) and borough to borough flows.

Every indicator is explained in a markdown cell of the notebook (what it represents, how it is computed, how to read it).

## How to run

```bash
pip install -r requirements.txt
jupyter notebook SANTENAC_FOURNEL_WANE_IBRAHIM_notebook.ipynb
```

Run all the cells. To start the Dash dashboard, set `LAUNCH_DASHBOARD = True` in the configuration cell, run the last code cell (`main`) and open http://127.0.0.1:8050.

## Main results

- Manhattan has 90.2% of the pickups, Queens only 9.0% but 23.7% of the revenue (airport trips).
- The demand peaks at 18h and is lowest at 4h.
- Four types of zones: airports, core Manhattan, nightlife, low-volume zones.
- The last week is the best forecast of the next week (MAPE 8.16% on the test week).
