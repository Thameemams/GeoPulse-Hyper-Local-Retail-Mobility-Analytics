# ***GeoPulse: Hyper-Local Retail Mobility Analytics***

## 📋 Executive Summary
GeoPulse addresses a critical challenge in retail real estate strategy, the reliance on static demographic and census data for high-stakes store opening decisions. Traditional approaches fail to capture dynamic intra-day foot traffic patterns, frequently leading to sub-optimal site placement and revenue cannibalization between nearby franchise locations.

This project delivers an enterprise-grade, geospatial analytics pipeline and interactive visualization suite that translates raw, anonymized mobile GPS mobility data into actionable location intelligence.

# TASK I
## 🎯 Aim of the Project

- **Transition to Dynamic Mobility Intelligence**: Replace traditional, static census datasets with real-time, high-resolution mobile GPS mobility data to capture actual human movement and footfall dynamics in urban retail environments.

- **Optimize Site Selection & Expansion Strategy**: Provide a rigorous geospatial framework to evaluate prospective retail locations based on empirical foot traffic density rather than surface-level demographics.

- **Mitigate Intra-Brand Cannibalism**: Accurately quantify spatial overlap and commuter interception rates to ensure new store placements capture net-new customers instead of cannibalizing traffic from existing outlets.

- **Enable Interactive Geospatial Visualizations**: Leverage spatial databases and Kepler.gl to generate dynamic, time-scrubbable footfall heatmaps that illustrate how pedestrian volume shifts across different hours of the day.

## 📌 Problem Definition
Traditional retail site selection relies heavily on static demographic markers, historical census records, and aggregate foot-traffic estimates. However, these static sources fail to capture the dynamic temporal shifts of modern urban movement—such as shifting morning commuter corridors, lunchtime foot-traffic peaks, and evening travel patterns.

Without granular, time-aware mobility data, expanding retail chains face two critical strategic risks:

- **Inaccurate Revenue Forecasting**: Relying on static resident demographics fails to account for transient non-resident foot traffic (e.g., commuters, office workers, tourists), leading to poor site valuation and suboptimal store placement.

- **Intra-Brand Revenue Cannibalization**: Without visibility into movement trajectories and footfall origins, retailers risk opening new locations that intercept existing customer flows. This results in severe self-cannibalization—where a new store merely absorbs revenue from an established nearby location rather than capturing net-new market share.

## About the Dataset
* Domain: Retail Strategy & Geospatial Analytics
* Dataset Source Code: df_master = pd.read_csv("geo_pulse_master_dataset.csv")
* Data Type: Comma Separated Values 
* Rows: 1000
* Columns: 15

## Key Features Evaluated include:
**1. Core Mobility & Ping Attributes:** ping_id,device_id,timestamp,latitude,longitude,horizontal_accuracy.

**2. Store Proximity & Catchment Attributes:** nearest_store_id,nearest_store_name,nearest_store_status,distance_to_store_meters,is_within_catchment.

**3. Commercial Zoning & Temporal Features:** zone_id,zone_name,zone_type,base_footfall_category.  

## Steps Required:

1.Data Loading and Initial Overview

2.Data Pre-processing

3.Exploratory Data Analysis (EDA)

4.Visualizations

5.Insight Generation and Report

# TASK II
## Dataset Loading and  Overview:
* Total no. of rows:1000
* Total no. of columns:15

## Data Quality Assessment:
* Count of non-null values: 1000
* No duplicate columns are found.
* The dataset is consistent throughout.
* Range index: 0 to 999, 1000 entries
* Datatype issues are found.
* Memory usage: 110.5+ KB.

## Summary Statistics of Numerical Features

The table below summarizes the distribution of the four primary numerical features across **1,000 mobile GPS ping records** in `df_master`:

| Metric | `latitude` | `longitude` | `horizontal_accuracy` (m) | `distance_to_store_meters` (m) |
| :--- | :---: | :---: | :---: | :---: |
| **Count** | 1,000 | 1,000 | 1,000 | 1,000 |
| **Mean** | 40.749215 | -73.984744 | 8.50 m | 1,552.00 m |
| **Std. Dev.** | 0.011539 | 0.012180 | 3.75 m | 877.89 m |
| **Min** | 40.709922 | -74.020713 | 2.00 m | 43.10 m |
| **25% (Q1)** | 40.741478 | -73.993245 | 5.30 m | 893.65 m |
| **50% (Median)** | 40.749250 | -73.984855 | 8.40 m | 1,425.65 m |
| **75% (Q3)** | 40.756597 | -73.976849 | 11.60 m | 2,111.53 m |
| **Max** | 40.785764 | -73.939195 | 15.00 m | 5,227.20 m |

### Key Takeaways:

* **Spatial Footprint (`latitude` & `longitude`):** Pings center around Midtown Manhattan (`40.7492° N, -73.9847° W`) with standard deviations of `0.0115°` and `0.0122°` (roughly `1.28 km` north-south and `1.03 km` east-west), spanning `40.7099°` to `40.7858°` latitude and `-74.0207°` to `-73.9392°` longitude.
* **GPS Signal Reliability (`horizontal_accuracy`):** Accuracy ranges from `2.0 m` to `15.0 m` (mean `8.50 m`, median `8.40 m`, std `3.75 m`), keeping location noise within street-level bounds for spatial joins.
* **Store Proximity & Catchment Spread (`distance_to_store_meters`):** Distances span `43.10 m` to `5,227.20 m` with a mean of `1,552.00 m` and median of `1,425.65 m` (std `877.89 m`). Because Q1 is `893.65 m`, most pings sit beyond a `500.0 m` walking catchment, highlighting why `is_within_catchment` is needed to isolate local store footfall from broader city movement.  

## ⚙️ Data Preprocessing & Pipeline Workflow

- **Dataset Synthesis & Enrichment:** Generated 1,000 mobility GPS pings across 50 devices in Midtown/Flatiron (`geo_pulse_master_dataset.csv`, 15 features), enriched with commercial zoning attributes, nearest store proximity, distance in meters, and a walking catchment flag.
- **Deduplication & Null Handling:** Cleaned duplicate records by `ping_id`, pruned entries missing critical identifiers or coordinates, and validated 0 remaining missing values across all rows.
- **Schema & Data Type Optimization:** Converted `timestamp` to `datetime64[ns]`, mapped identifiers to string primitives, cast spatial metrics to `float64`, and converted low-cardinality store and zoning tags to optimized `category` dtypes.
- **Spatial Bounds & Precision Filtering:** Filtered out low-precision GPS pings (`horizontal_accuracy` > 20m), validated latitude/longitude bounds, and enforced non-negative distance metrics.
- **Catchment & Field Standardization:** Uniformly trimmed whitespace, uppercased store statuses (`EXISTING`: 545, `PROPOSED`: 455), and recalculated a strict 500m walking radius catchment flag (`True`: 97 pings / 9.7%).
- **Temporal Feature Engineering:** Extracted `event_date`, `event_hour` (6 AM – 10 PM), hourly `hour_bucket`, and segmented activity into commuter windows (`Morning Commute`, `Midday`, `Evening Rush`, `Off-Peak`).
- **Sorting & Export Pipeline:** Chronologically sorted pings by `device_id` and `timestamp`, exported the cleaned master set (`geo_pulse_cleaned_dataset.csv`), and isolated active catchment traffic for downstream footfall analytics.

# TASK III
## Exploratory Data Analysis
<!-- ========================================== -->
<!-- SECTION: EXPLORATORY DATA ANALYSIS & INSIGHTS -->
<!-- ========================================== -->

## 📊 Exploratory Data Analysis & Strategic Insights

GeoPulse shifts location analytics from static census boundaries to real-time, time-aware mobility data. Below is the empirical evaluation of pedestrian movement across Midtown South and Flatiron, NYC.

---

### 1. Mobility Data Quality & Precision Baseline

| Metric | Output Value | Strategic Significance |
| :--- | :--- | :--- |
| **Total Mobility Pings** | `1,000` | Analyzed across 50 unique device identifiers (`device_id`). |
| **Mean GPS Accuracy** | `8.5 m` | Ranging from 2.0 m to 15.0 m (all pings $\le 20.0\text{ m}$). |
| **High-Precision Hotspot** | `5.1 m` | 272 pings in Flatiron achieved sub-6m accuracy for micro-spatial modeling. |

---

### 2. Catchment Analysis (500m Walking Radius)

Relying on aggregate neighborhood footfall often overestimates active store visits. GeoPulse filters strictly by `is_within_catchment == True` ($\le 500\text{ m}$) to evaluate true foot traffic conversion potential.

# TASK IV
## 📊 Executive Power BI Dashboard & Visual Analytics

# TASK V
## Summary & Recommendations
