# NYC Yellow Taxi, January 2024

Final project of *Programming for Data Science* (ESILV). We follow the Knowledge Discovery in Databases (KDD) process to extract information from a multidimensional dataset and present it in a Dash dashboard.

## Team

- SANTENAC Noham (team leader)
- FOURNEL Valentin
- WANE Ismael
- IBRAHIM Cyril

## Data

| File | Content | Source |
|---|---|---|
| `data/yellow_tripdata_2024-01.parquet` | NYC TLC Yellow Taxi Trip Records, January 2024 (2,964,624 trips, 19 columns) | [TLC trip record data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) |
| `data/taxi_zone_lookup.csv` | borough and name of the 265 taxi zones, joined by `LocationID` | same page |
| `data/taxi_zones.geojson` | boundaries of the taxi zones, used for zone positions and the map | [NYC Open Data, NYC Taxi Zones](https://data.cityofnewyork.us/Transportation/NYC-Taxi-Zones/8meu-9t5y) |

Dimensions: **temporal** (pickup and dropoff time), **spatial** (pickup and dropoff zone, zone position) and **analytical** (distance, fare, tip, passengers, payment type).

## Repository content

| Path | Description |
|---|---|
| `SANTENAC_notebook.ipynb` | the full analysis: functions, `main()`, results and interpretation (executed, outputs saved) |
| `SANTENAC_slides.pdf` | presentation slides in French (10 slides, 5 minutes), the PDF deliverable |
| `SANTENAC_slides.pptx` | the same slides in PowerPoint, with French speaker notes (what each speaker says, about 5 minutes in total) |
| `SANTENAC_dashboard.pdf` | evidence that the Dash dashboard works: screenshots of every page of the live app, with the filters in use |
| `SANTENAC_dashboard.html` | standalone copy of the dashboard's default view, opens in any browser (hover works, filters need the live app) |
| `results/` | every chart of the notebook as a PNG, and the dashboard screenshots |
| `data/` | the three data files |
| `requirements.txt` | pinned Python libraries (Python 3.12) |

## The four queries

1. **Grouping**: trips, average fare, duration and airport share by pickup hour; trips, fare, distance and spending share by borough; average demand by weekday and hour.
2. **Frequent pattern mining**: Apriori and association rules (support, confidence, lift) on discretised trip characteristics, with repeated rules removed.
3. **Temporal**: forecast of the hourly demand with four models (seasonal naive, mean of 2 weeks, Holt-Winters 24h and 168h), compared on the last 7 days of January.
4. **Spatial**: K-Means clustering of the pickup zones on their behaviour and position (k chosen with the silhouette score), zone map and borough-to-borough flows.

Every indicator and every cleaning decision is explained in a markdown cell of the notebook.

## Main results

- Manhattan has 90.2% of the trips. Queens has 9.0% of the trips but 23.7% of the recorded spending (airport trips).
- Demand peaks at 18h (193,702 trips), 16 times the 4h level.
- Five zone clusters: Airports, Core Manhattan, Nightlife (the Village: 24% of all night pickups), Lower Manhattan, Upper Manhattan and Queens.
- The last week is the best forecast of the next week (MAPE 8.2% on the test week); Holt-Winters needs more history.

## How to run

Python 3.12 is required (the pinned versions do not install on 3.13).

**Windows (PowerShell)**, from the repository folder:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyter notebook SANTENAC_notebook.ipynb
```

**macOS / Linux**:

```bash
python3.12 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m jupyter notebook SANTENAC_notebook.ipynb
```

Then **Kernel > Restart & Run All**. The run takes about one minute. The last code cell (`main()`) shows every table and chart and launches the dashboard inside the notebook; it is also at http://127.0.0.1:8050.

Options (environment variables, set before starting Jupyter):

- `PFDS_BATCH=1` runs everything without starting the Dash server (useful for `nbconvert`).
- `PFDS_PNG=0` skips the PNG copies of the charts if the PNG exporter (`kaleido`) causes trouble on your machine; the interactive charts are unchanged.

To re-execute the notebook and save its outputs without opening Jupyter (PowerShell):

```powershell
$env:PFDS_BATCH = "1"
.\.venv\Scripts\python.exe -m jupyter nbconvert --to notebook --execute --inplace SANTENAC_notebook.ipynb
Remove-Item Env:PFDS_BATCH
```
