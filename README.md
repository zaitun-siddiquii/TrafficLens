# TrafficLens
### Exploratory Analysis of Interstate Traffic and Weather Patterns

TrafficLens is a Python-based exploratory data analysis project that investigates hourly traffic volume on the westbound I-94 interstate between Minneapolis and St. Paul, Minnesota.

The project uses real-world traffic, weather and holiday data to identify temporal traffic patterns, examine relationships between variables and communicate findings through visualizations.

## Project Objectives

- Explore and understand a real-world traffic dataset.
- Inspect data quality, missing values and duplicate records.
- Clean the dataset and create useful time-based features.
- Analyze traffic patterns by hour, day of the week and month.
- Investigate relationships between traffic volume, weather conditions and holidays.
- Present findings through clear, informative visualizations.

## Dataset

**Source:** [UCI Machine Learning Repository — Metro Interstate Traffic Volume](https://archive.ics.uci.edu/dataset/492/metro+interstate+traffic+volume)

The dataset contains 48,204 hourly observations collected between 2012 and 2018 at Minnesota Department of Transportation Automatic Traffic Recorder station 301 on westbound I-94.

It includes nine columns covering:

| Column | Description |
|---|---|
| `holiday` | Recorded holiday |
| `temp` | Average temperature (Kelvin) |
| `rain_1h` | Rainfall during the hour (mm) |
| `snow_1h` | Snowfall during the hour (mm) |
| `clouds_all` | Cloud cover (%) |
| `weather_main` | Main weather category |
| `weather_description` | Detailed weather description |
| `date_time` | Date and time of observation |
| `traffic_volume` | Reported hourly traffic volume |

**Dataset citation:**

Hogue, J. (2019). *Metro Interstate Traffic Volume* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5X60B.

License: Creative Commons Attribution 4.0 International (CC BY 4.0).

## Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

## Project Workflow

1. **Data loading and inspection** — imported the dataset and examined its structure, dimensions and descriptive statistics.
2. **Data quality assessment** — investigated missing values, exact duplicates and repeated timestamps.
3. **Data cleaning** — removed 17 exact duplicate records, leaving 48,187 observations.
4. **Feature engineering** — converted the timestamp column and extracted hour, day, month and year. Created holiday and weekday/weekend indicators.
5. **Exploratory analysis** — used filtering, sorting, grouping and aggregation to investigate traffic patterns.
6. **Relationship analysis** — examined correlations and compared traffic across weather and holiday categories.
7. **Visualization** — created charts to communicate the major findings.

## Key Findings

### Traffic Patterns

- Average traffic volume was highest at 4 PM, at approximately 5,664 vehicles.
- The lowest hourly average occurred at 3 AM, at approximately 371 vehicles.
- Friday had the highest average traffic across the week, while Sunday had the lowest.
- June recorded the highest monthly average, while December recorded the lowest.
- Weekdays generally showed higher traffic volumes than weekends.

### Weather Relationships

- Temperature showed a weak positive correlation with traffic volume (0.130).
- Cloud cover showed a very weak positive correlation (0.067).
- Rainfall and snowfall had negligible linear correlations with traffic volume.
- An unusually large rainfall observation of 9,831.30 mm was identified and retained for investigation.

### Holiday Patterns

Recorded holidays had an average traffic volume of approximately 865, compared with approximately 3,263 on ordinary days. This comparison should be interpreted cautiously because the holiday group contained only 61 observations.

## Visualizations

### Hourly Traffic Volume
![Average traffic volume by hour](outputs/figures/hourly_traffic.png)

### Weekday Traffic Comparison
![Average traffic volume across the week](outputs/figures/weekday_traffic.png)

### Monthly Traffic Patterns
![Monthly traffic heatmap](outputs/figures/monthly_traffic.png)

### Weather Correlations
![Weather correlation dot plot](outputs/figures/traffic_correlations.png)

### Weekday vs Weekend Distribution
![Weekday and weekend traffic distribution](outputs/figures/weekday_weekend_distribution.png)

## Project Structure

```text
TrafficLens/
│
├── data/
│   └── raw/
│       └── Metro_Interstate_Traffic_Volume.csv
│
├── notebooks/
│   └── traffic_analysis.ipynb
│
├── outputs/
│   └── figures/
│       ├── hourly_traffic.png
│       ├── weekday_traffic.png
│       ├── monthly_traffic.png
│       ├── traffic_correlations.png
│       └── weekday_weekend_distribution.png
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Running the Project

Clone the repository:

```bash
git clone <repository-url>
cd TrafficLens
```

Create and activate a virtual environment:

```bash
python -m venv .venv
```

On Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Open `notebooks/traffic_analysis.ipynb` in VS Code or Jupyter Notebook and run the cells.

## Limitations

- The analysis identifies associations, not causal relationships.
- Holiday and some weather categories have relatively small sample sizes.
- Pearson correlation captures linear relationships and may not identify more complex patterns.
- The extreme rainfall observation requires further source-level verification.

## Conclusion

TrafficLens demonstrates a practical data analysis workflow using Python, from loading and cleaning a real-world dataset to exploring patterns, investigating relationships and communicating findings through visualizations.

The analysis highlights clear temporal variations in interstate traffic, while the observed linear relationships between weather variables and traffic volume are comparatively weak.
