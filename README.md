# Weather ETL Pipeline 

## Project Overview
This project builds a simple ETL (Extract, Transform, Load) pipeline that
retrieves real-time weather data for multiple cities from the OpenWeather API,
cleans and structures it with Pandas, and stores it for analysis in CSV format.
A basic analysis is then performed to compare weather
conditions across cities.

## Data Source
- **API:** [OpenWeather Current Weather Data API](https://openweathermap.org/api)
- **Cities collected:** Lagos, Kano, Port Harcourt, Abuja, Enugu, London 
- **Fields retrieved:** city, country, temperature, feels-like temperature,
  humidity, weather condition, weather description, wind speed, timestamp.

## ⚙️ How the Pipeline Works

### 1. Extract
The script queries the OpenWeather Map API using a modular function `extract_weather_data(cities)` to pull real-time weather metrics. It features:
* Dynamic URL parameterization.
* Connection timeout safeguards (`timeout=10`).
* Dynamic status code monitoring (warns and skips failed requests instead of crashing).

### 2. Transform
Raw JSON payloads are parsed and cleaned within `transform_weather_data(raw_records)`:
* **Key-Value Extraction:** Isolates target metrics (Temperature, Feels Like, Humidity, Wind Speed, Weather Conditions).
* **Type Enforcement:** Automatically converts columns to numeric values (`pd.to_numeric`).
* **Text Normalization:** Strips trailing whitespaces and enforces proper title casing on string elements (`.str.strip().str.title()`).
* **Missing Value Handling:** Drops incomplete records dynamically (`.dropna()`).

### 3. Load
The structured Pandas DataFrame is loaded using `load_to_csv(df, filepath)` to generate a flat CSV file ready for database injection or visualization tools like Power BI / Tableau.

---

## 📊 Live Sample Output

The pipeline successfully monitors: **Lagos, Abuja, Kano, Port Harcourt, and Enugu**.

### Cleaned Dataset Preview:
| City | Country | Temperature (°C) | Feels Like (°C) | Humidity (%) | Weather Condition | Description | Wind Speed (m/s) | Retrieved At (UTC) |
|---|---|---|---|---|---|---|---|---|
| Lagos | NG | 27.72 | 31.14 | 78 | Rain | light rain | 3.71 | 2026-07-14 12:11:43 |
| Abuja | NG | 26.40 | 26.40 | 76 | Rain | light rain | 1.70 | 2026-07-14 12:11:43 |
| Kano | NG | 34.45 | 35.18 | 36 | Clouds | overcast clouds | 1.79 | 2026-07-14 12:11:43 |
| Port Harcourt | NG | 27.76 | 30.58 | 73 | Rain | moderate rain | 4.38 | 2026-07-14 12:11:43 |
| Enugu | NG | 27.35 | 30.31 | 78 | Rain | light rain | 2.28 | 2026-07-14 12:11:43 |



## Tools Used
- Python 3
- `requests` — API calls
- `pandas` — data cleaning and transformation
- Google colab / Jupyter Notebook

## Steps Taken
1. Created a free OpenWeather account and generated an API key.
2. Wrote `week_7-task_weather_etl_pipeline.ipynb` to extract, transform, load, and analyze the data.
3. Ran the pipeline and reviewed the output CSV.
4. Performed basic analysis (hottest/coldest city, highest humidity, condition comparison).
5. Documented the process in this README.
6. Recorded a demo video walking through each step.

## Key Findings
* **Temperature Extremes:** Kano represents the maximum climate peak (~34.5°C), whereas the Middle Belt (Abuja) holds the lowest current temperature (~26.4°C).
* **Atmospheric Moisture:** Southern coastal/forest zones (Lagos & Enugu) experience the highest humidity peaks (~78%), while Northern arid zones (Kano) drop significantly lower (~36%).
* **Regional Systems:** Rain is heavily concentrated throughout the Southern and Middle Belt regions, contrasted with overcast conditions in the far North.


## How to Run
```bash
pip install -r requirements.txt
export OPENWEATHER_API_KEY=your_api_key_here   # or edit API_KEY in the script
python week_7_task_weather_etl_pipeline.ipynb
```

