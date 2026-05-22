# 🌍 Worldwide Earthquake Events — End-to-End Data Engineering Pipeline on Microsoft Fabric

[![Microsoft Fabric](https://img.shields.io/badge/Microsoft_Fabric-Data_Engineering-0078D4?logo=microsoft)](https://www.microsoft.com/en-us/microsoft-fabric)
[![PySpark](https://img.shields.io/badge/PySpark-3.5-E25A1C?logo=apachespark)](https://spark.apache.org/docs/latest/api/python/)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Power BI](https://img.shields.io/badge/Power_BI-Report-F2C811?logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

> A production-style data pipeline that ingests live earthquake data from the **USGS API**, processes it through a **Bronze → Silver → Gold** medallion architecture on **Microsoft Fabric**, and delivers business-ready insights through an interactive **Power BI** dashboard.

---

## 📋 Project Overview

This project demonstrates an **end-to-end data engineering workflow** built entirely on Microsoft Fabric. It pulls daily earthquake events from the U.S. Geological Survey's public API, transforms the raw GeoJSON into clean, enriched, analytics-ready data, and visualizes worldwide seismic activity in Power BI — all orchestrated by a scheduled Data Factory pipeline.

**What this project demonstrates:**
- Building a real-world **medallion architecture** (Bronze / Silver / Gold) on a modern Lakehouse
- Orchestrating multi-stage notebooks with **Data Factory pipelines** and parameter passing
- Working with **REST APIs**, JSON, and **PySpark** transformations at scale
- Enriching data with **reverse geocoding** UDFs
- Delivering insights through **Power BI** on top of the Lakehouse SQL endpoint

---

## 🏗️ Architecture

<img width="1267" height="351" alt="image" src="https://github.com/user-attachments/assets/01931551-186f-4404-b726-c288c1d50a48" />


| Stage | Purpose | Output |
|---|---|---|
| 🟫 **Bronze** | Ingest raw GeoJSON from USGS API | `Files/{date}_earthquake_data.json` |
| ⬜ **Silver** | Flatten, cast timestamps, select relevant fields | `earthquake_events_silver` Delta table |
| 🟨 **Gold** | Reverse-geocode coordinates → country, classify significance | `earthquake_events_gold` Delta table |
| 📊 **Power BI** | Interactive map + KPIs over the Gold table | Worldwide Earthquake Events report |

---

## 📊 Dashboard Preview

The final Power BI report shows total earthquakes, peak significance, and a bubble map of worldwide events filterable by date and significance class (High / Moderate / Low).

![Power BI Dashboard](images/dashboard.png)

---

## 🔄 Pipeline Orchestration

A Data Factory pipeline runs the three notebooks in sequence and passes a `start_date` parameter (set dynamically with `@formatDateTime(adddays(utcNow(), -1), 'yyyy-MM-dd')`) so each run ingests the previous day's data.

<img width="1568" height="784" alt="image" src="https://github.com/user-attachments/assets/27e1ed6e-ffa7-47b5-9fee-abbbb32e0d2d" />


---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Cloud Platform** | Microsoft Fabric |
| **Orchestration** | Fabric Data Factory (Pipelines) |
| **Storage** | OneLake + Lakehouse (Delta format) |
| **Compute** | Spark notebooks (PySpark) |
| **Languages** | Python, PySpark, SQL |
| **Libraries** | `requests`, `pyspark.sql`, `reverse_geocoder` |
| **Data Source** | [USGS Earthquake API](https://earthquake.usgs.gov/fdsnws/event/1/) |
| **Visualization** | Power BI (DirectLake mode) |

---

## 📁 Repository Structure

```
Earthquake-Data-Engineering-Fabric/
│
├── notebooks/
│   ├── 01_Bronze_Layer_Processing.ipynb     # Raw API ingestion → JSON in Lakehouse Files
│   ├── 02_Silver_Layer_Processing.ipynb     # Flatten + type-cast → Delta table
│   └── 03_Gold_Layer_Processing.ipynb       # Enrichment + classification → business table
│
├── images/
│   ├── architecture.png                     # End-to-end architecture diagram
│   ├── pipeline.png                         # Fabric pipeline run screenshot
│   ├── dashboard.png                        # Power BI report
│   └── gold_table_sample.png                # Sample of the final dataset
│
├── docs/
│   ├── data_dictionary.md                   # Column-level documentation
│   └── setup_guide.md                       # Step-by-step deployment instructions
│
├── .gitignore
├── LICENSE
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites
- A **Microsoft Fabric** workspace (Trial or Capacity-backed)
- Fabric admin or contributor role
- Familiarity with Python, PySpark, and basic data engineering concepts
- Power BI Desktop (optional, for editing the report)

### Setup Steps

1. **Create a Lakehouse** named `earthquakes_lakehouse` in your Fabric workspace.

2. **Import the three notebooks** from the `notebooks/` folder and attach them to the lakehouse.

3. **Install the `reverse_geocoder` library** in your Fabric environment (required by the Gold notebook).

4. **Create a Data Factory pipeline** with three sequential Notebook activities:
   - Bronze Notebook → Silver Notebook → Gold Notebook
   
5. **Add a pipeline parameter** named `start_date` with the expression:
   ```
   @formatDateTime(adddays(utcNow(), -1), 'yyyy-MM-dd')
   ```
   And pass it to each notebook as a base parameter.

6. **Run the pipeline** — once it succeeds, connect Power BI to the Lakehouse SQL endpoint and build your report on `earthquake_events_gold`.

7. **(Optional)** Add a daily schedule trigger to the pipeline for continuous ingestion.

> 📖 See [`docs/setup_guide.md`](docs/setup_guide.md) for the full walkthrough with screenshots.

---

## 📐 Data Model — `earthquake_events_gold`

| Column | Type | Description |
|---|---|---|
| `id` | string | Unique identifier for each earthquake event |
| `latitude` | double | Latitude of the epicenter |
| `longitude` | double | Longitude of the epicenter |
| `elevation` | double | Depth/elevation of the event (meters) |
| `title` | string | Human-readable event title |
| `place_description` | string | Textual location description (e.g. "21 km W of …") |
| `sig` | bigint | Significance score assigned by USGS |
| `mag` | double | Earthquake magnitude |
| `magType` | string | Magnitude scale used (e.g. `md`, `ml`, `mb`) |
| `time` | timestamp | When the event occurred (UTC) |
| `updated` | timestamp | When the record was last updated |
| `country_code` | string | ISO country code (added via reverse-geocoding UDF) |
| `sig_class` | string | `Low` (<100), `Moderate` (100–499), `High` (≥500) |

---

## 💡 Key Engineering Highlights

- **Medallion architecture** with clear separation of raw, refined, and business layers
- **Parameter-driven pipelines** — `start_date` flows from Data Factory into every notebook for idempotent, replayable runs
- **Schema flattening** of nested GeoJSON using `col('geometry.coordinates').getItem(...)`
- **Time conversion** from Unix milliseconds to native Spark `TimestampType`
- **Custom UDF** for offline reverse-geocoding via the `reverse_geocoder` library — avoids API rate limits
- **Conditional classification** with PySpark `when().otherwise()` for the `sig_class` business rule
- **DirectLake** in Power BI for live querying without data import

---

## 📚 What I Learned

- Designing **idempotent, parameterized pipelines** that can backfill any historical date
- Debugging real Fabric issues — e.g., a subtle `yyyy-mm-dd` (minutes!) vs `yyyy-MM-dd` (month) format bug in pipeline expressions
- Working across **multiple Fabric experiences** (Data Factory + Data Engineering + Power BI) in a single integrated workspace
- Writing clean, layered PySpark transformations that scale with data volume

---

## 🔗 Data Source

Earthquake data is sourced from the **U.S. Geological Survey (USGS) Earthquake Hazards Program** public API:  
`https://earthquake.usgs.gov/fdsnws/event/1/query?format=geojson&starttime={start}&endtime={end}`

---

## 🤝 Connect

If you found this project useful or want to discuss data engineering, feel free to reach out:

- **LinkedIn:** [your-linkedin-url]
- **Portfolio:** [your-portfolio-url]
- **Email:** [your-email]

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

⭐ **If this project helped you, consider giving it a star!**
