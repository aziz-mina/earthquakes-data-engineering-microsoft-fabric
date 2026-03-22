<h1 align="center">Earthquakes Data Engineering with Microsoft Fabric</h1>

<p align="center">
  An end-to-end data engineering pipeline ingesting worldwide earthquake events from the USGS API,<br/>
  processed through a Medallion Architecture (Bronze → Silver → Gold),<br/>
  and delivered as business-ready analytics via Power BI.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/PySpark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white"/>
  <img src="https://img.shields.io/badge/Microsoft%20Fabric-0078D4?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Delta%20Lake-003366?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Power%20BI-742774?style=for-the-badge&logo=powerbi&logoColor=white"/>
</p>

---

## Table of Contents

- [Table of Contents](#table-of-contents)
- [Overview](#overview)
- [Architecture](#architecture)
- [Power BI Dashboard](#power-bi-dashboard)
- [Project Structure](#project-structure)
- [Data Pipeline](#data-pipeline)
  - [Bronze Layer](#bronze-layer)
  - [Silver Layer](#silver-layer)
  - [Gold Layer](#gold-layer)
- [Data Schema](#data-schema)
- [Technologies Used](#technologies-used)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)

---

## Overview

This project demonstrates a real-world data engineering pipeline using Microsoft Fabric. Earthquake event data is fetched from the **USGS API**, stored in a Lakehouse, transformed using PySpark, enriched with geospatial data, and visualized in Power BI.

- **Data Source:** USGS Earthquake API (GeoJSON format)
- **Output:** Delta Tables in Microsoft Fabric Lakehouse
- **Orchestration:** Microsoft Fabric Data Factory (parameterized by date range)

---

## Architecture

![Architecture Diagram](assets/architecture.png)

> **Orchestration:** Data Factory triggers all three notebooks sequentially, passing `start_date` and `end_date` as parameters.

![Data Factory Pipeline](assets/pipeline.png)

---

## Power BI Dashboard

![Power BI Dashboard](assets/powerbi.png)

---

## Project Structure

```text
📦 earthquakes-data-engineering-microsoft-fabric/
│
├── 📓 01_bronze_raw_ingestion.ipynb        # Raw data ingestion from USGS API → JSON in Lakehouse Files
├── 📓 02_silver_transformation.ipynb       # JSON → flattened PySpark DataFrame → earthquake_events_silver
├── 📓 03_gold_enrichment.ipynb             # Enrichment with country_code & sig_class → earthquake_events_gold
│
├── 📁 assets/                              # Images and diagrams for documentation
│   ├── 🖼️ architecture.png                 # Architecture diagram
│   ├── 🖼️ pipeline.png                     # Data Factory pipeline execution screenshot
│   └── 🖼️ powerbi.png                      # Power BI dashboard screenshot
│
├── 📄 README.md                            # Project overview and instructions
└── ⚖️ LICENSE                              # MIT License
```

---

## Data Pipeline

### Bronze Layer

**Notebook:** `01_bronze_raw_ingestion.ipynb`

- Calls the USGS GeoJSON API with a parameterized date range
- Extracts the `features` array from the GeoJSON response
- Saves raw JSON to Lakehouse at `/lakehouse/default/Files/{start_date}_earthquake_data.json`

**Tech:** Python (`requests`, `json`)
**Output:** Raw JSON file in Lakehouse Files

---

### Silver Layer

**Notebook:** `02_silver_transformation.ipynb`

- Reads raw JSON using `spark.read.json()`
- Flattens nested GeoJSON structure (`geometry.coordinates`, `properties.*`)
- Converts `time` and `updated` from Unix milliseconds to `TimestampType`
- Appends cleaned data to a Delta table

**Tech:** PySpark (`pyspark.sql.functions`, `pyspark.sql.types`)
**Output:** Delta table — `earthquake_events_silver`

<details>
<summary>View Silver Layer Transformations</summary>

| Raw Field | Transformed Column | Type |
| --- | --- | --- |
| `geometry.coordinates[0]` | `longitude` | Double |
| `geometry.coordinates[1]` | `latitude` | Double |
| `geometry.coordinates[2]` | `elevation` | Double |
| `properties.title` | `title` | String |
| `properties.place` | `place_description` | String |
| `properties.sig` | `sig` | BigInt |
| `properties.mag` | `mag` | Double |
| `properties.magType` | `mag_type` | String |
| `properties.time` | `time` | Timestamp |
| `properties.updated` | `updated` | Timestamp |

</details>

---

### Gold Layer

**Notebook:** `03_gold_enrichment.ipynb`

- Reads from `earthquake_events_silver` filtered by `start_date`
- Adds `country_code` via batch reverse geocoding (Pandas UDF using `reverse_geocoder` library)
- Adds `sig_class` significance classification:
  - **Low** — sig < 100
  - **Moderate** — 100 <= sig < 500
  - **High** — sig >= 500
- Appends enriched data to final Delta table

**Tech:** PySpark, Pandas UDF, `reverse_geocoder`
**Output:** Delta table — `earthquake_events_gold`

---

## Data Schema

<details>
<summary>View Full Schema — earthquake_events_gold</summary>

| Column | Type | Description |
| --- | --- | --- |
| `id` | String | Unique event identifier |
| `latitude` | Double | Latitude of the earthquake |
| `longitude` | Double | Longitude of the earthquake |
| `elevation` | Double | Elevation in meters |
| `title` | String | Event title |
| `place_description` | String | Human-readable location |
| `sig` | BigInt | USGS significance score |
| `mag` | Double | Earthquake magnitude |
| `mag_type` | String | Magnitude scale type |
| `time` | Timestamp | Event time (UTC) |
| `updated` | Timestamp | Last updated time (UTC) |
| `country_code` | String | ISO country code (reverse geocoded) |
| `sig_class` | String | Low / Moderate / High |

</details>

---

## Technologies Used

| Technology | Purpose |
| --- | --- |
| **Microsoft Fabric** | Cloud platform (Lakehouse, Notebooks, Data Factory, Power BI) |
| **Python** | Bronze layer API ingestion |
| **PySpark** | Silver and Gold layer data transformation |
| **Delta Lake** | Storage format for Silver and Gold tables |
| **USGS Earthquake API** | Data source (GeoJSON format) |
| **reverse_geocoder** | Offline reverse geocoding for country code enrichment |
| **Power BI** | Final reporting and visualization |

---

## Prerequisites

- Microsoft Fabric account with Contributor access to a workspace
- Data Engineering and Data Factory enabled in your Fabric capacity
- Power BI access for visualization

---

## Getting Started

1. **Set up a Lakehouse** in your Microsoft Fabric workspace
2. **Import all three notebooks** into Fabric Data Engineering
3. **Attach the Lakehouse** to all three notebooks
4. **Install the dependency** on your Spark environment: `reverse_geocoder`
5. **Create a Data Factory pipeline** that runs notebooks sequentially:
   - Pass `start_date` and `end_date` as parameters to each notebook
   - Execution order: Bronze -> Silver -> Gold
6. **Connect Power BI** to `earthquake_events_gold` Delta table for visualization
