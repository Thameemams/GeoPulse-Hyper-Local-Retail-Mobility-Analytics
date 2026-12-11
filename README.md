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

### 3. Spatial Allocation & Cannibalization Risk Assessment

To mitigate intra-brand cannibalization between existing outlets and prospective expansions, pings were evaluated against both store locations:

* **Store A — 5th Ave** (`EXISTING`)
* **Store B — Proposed 6th Ave** (`PROPOSED`)

#### Store Comparison Summary

| Store Location | Status | Proximity Share | Within 500m Catchment | Catchment Conversion Rate |
| :--- | :--- | :--- | :--- | :--- |
| **Store A (5th Ave)** | Existing | `54.5%` (545 pings) | `49` pings | **9.0%** |
| **Store B (6th Ave)** | Proposed | `45.5%` (455 pings) | `48` pings | **10.5%** |

#### Cannibalization & Overlap Analysis

* **Proposed Corridor Reach:** **402 pings (40.2%)** map closest to the *Proposed 6th Ave* site within a 2,500m radius, with an average distance of **1,282.7 meters**.
* **Strategic Takeaway:** Store B demonstrates a slightly higher localized catchment rate (**10.5%**) than Store A (**9.0%**). However, the high volume of traffic flowing between 5th Ave and 6th Ave indicates significant trajectory overlap. Store B risks intercepting existing customer flows from 5th Ave rather than drawing exclusively net-new market share, warranting careful commuter trajectory tracking before final site acquisition.

---

### 4. Temporal Dynamics & Commuter Window Segmentation

Analyzing footfall across hourly buckets reveals distinct operational demand windows across the day:

| Commuter Window | Hour Range | Ping Count | Proportion (%) | Primary Dynamics & Operational Impact |
| :--- | :--- | :--- | :--- | :--- |
| **Midday Peak** | 11:00 – 16:00 | 344 | **34.4%** | Peak lunchtime foot traffic and retail dining movement. |
| **Morning Commute** | 06:00 – 10:00 | 316 | **31.6%** | High-density transit corridor movement; peak hours at 08:00 (68 pings) and 10:00 (72 pings). |
| **Evening Rush** | 17:00 – 21:00 | 284 | **28.4%** | Post-work travel and evening shopping; 179 pings occur within 1,500m of store locations. |
| **Off-Peak** | 22:00 – 05:00 | 56 | **5.6%** | Low residential baseline activity. |

* **Strategic Takeaway:** Traffic is heavily concentrated between **06:00 and 21:00 (94.4% of total volume)**. Retail concepts targeting morning coffee commuters or lunchtime quick-service dining stand to benefit most from these specific spatial corridors.

---

### 5. Zonal Footfall Profiling

Comparing commercial zoning definitions against mobility distributions highlights how urban land-use dictates footfall types:

* **Flatiron Retail District** *(Mixed-Use Commercial / Shopping District)*
  * **Volume:** **536 pings (53.6%)**
  * **Footfall Profile:** Driven by retail shoppers, evening leisure, and mixed pedestrian traffic.
* **Midtown South Commercial** *(High-Density Commercial / Transit Hub & Office Corridor)*
  * **Volume:** **464 pings (46.4%)**
  * **Footfall Profile:** Driven by office workers, morning transit routes, and structured lunch breaks.

### 💡 Key Strategic Recommendations

| Recommendation | Action Item | Rationale & Analytical Basis |
| :--- | :--- | :--- |
| **1. Conditional Expansion (Store B — 6th Ave)** | Proceed with site evaluation contingent on origin-destination (O-D) trajectory tracking. | Offers a higher localized 500m catchment rate (`10.5%` vs. `9.0%` at 5th Ave), but corridor overlap risks cannibalizing existing 5th Ave footfall rather than capturing net-new west-side transit traffic. |
| **2. Shift & Inventory Optimization** | Align staffing, prep, and restocking with peak demand windows (`07:00–10:00` and `12:00–14:00`). | Captures the Morning Commute and Midday Peak surges, where footfall is heavily concentrated (`94.4%` of daily pings occur between `06:00` and `21:00`). |
| **3. Spatial Catchment Filtering** | Enforce a $\le 500\text{m}$ walking catchment filter across future site models. | Separates high-intent pedestrian visits (`9.7%` of pings) from pass-by and transit corridor noise (`90.3%`), improving unit-economic forecasts. |

# TASK IV
## 📊 Executive Power BI Dashboard & Visual Analytics

To translate hyper-local mobility pings into actionable site-selection intelligence, an interactive **Power BI Dashboard** was built on top of the cleaned `Mobility_Data` layer (`geo_pulse_cleaned_dataset.xlsx`). The dashboard enables retail expansion teams to compare existing store performance against proposed locations across spatial, temporal, and catchment dimensions.

---

### 🏛️ Dashboard Architecture & Key Visuals

1. **Top-Level KPI Header (Footfall Pulse):**
   * **Total Mobility Pings:** Tracks total spatial signal volume (**1,000 pings** across the 06:00–22:59 window).
   * **Unique Devices Tracked:** Measures distinct consumer reach (**50 unique devices**).
   * **Catchment Penetration Rate:** Highlights the share of pings falling inside target store trade areas (**9.7%** / **97 catchment pings**).
   * **Average Distance to Nearest Store:** Monitors proximity spread (**1,552.0 m** mean; **1,425.7 m** median).

2. **Geospatial & Site Comparison Visuals:**
   * **GPS Ping Footprint: Longitude vs. Latitude by Nearest Store:** Plots exact `latitude` and `longitude` coordinates colored by `nearest_store_name`. 
   * **Existing vs. Proposed Store Comparison:** Contrasts **Store A - 5th Ave (EXISTING)** (**545 pings**, **49** catchment pings, **1,605.2 m** avg distance) against **Store B - Proposed 6th Ave (PROPOSED)** (**455 pings**, **48** catchment pings, **1,488.2 m** avg distance) to validate site viability.

3. **Temporal & Zone Intelligence:**
   * **Time-Period & Hourly Distribution:** Tracks traffic surges across **Midday (344 pings)**, **Morning Commute (316)**, **Evening Rush (284)**, and **Off-Peak (56)**, alongside hourly peaks (`event_hour` 7–10 and 13).
   * **Commercial Zone Breakdown:** Evaluates footfall density across **Flatiron Retail District** (**536 pings**) and **Midtown South Commercial** (**464 pings**).

---

### 🎛️ Interactive Slicers
* **Store & Status (`nearest_store_name`, `nearest_store_status`):** Isolate existing vs. proposed store trade areas.
* **Commercial Zone & Time Period (`zone_name`, `time_period`):** Analyze rush-hour vs. midday footfall shifts.
* **Catchment Filter (`is_within_catchment`):** Focus exclusively on high-intent traffic inside the store catchment radius.

# TASK V
## Summary & Recommendations

## Project Summary

* **Core Objective:** Built **GeoPulse**, a hyper-local retail mobility analytics workflow in Python and Power BI that evaluates dynamic GPS footfall, store catchment reach, commuter time windows, and intra-brand cannibalization risk across Midtown South and Flatiron (`1,000` cleaned pings across `50` unique devices).
* **Data Quality & Preprocessing:** Deduplicated records on `ping_id`, validated coordinate bounds and GPS precision (`2.0 m` to `15.0 m`, mean `8.5 m`, all pings `<= 20.0 m`), standardized string fields and store statuses (`EXISTING`: `545` pings / `54.5%`; `PROPOSED`: `455` pings / `45.5%`), and engineered temporal buckets (`event_date`, `event_hour`, `hour_bucket`, `time_period`).
* **Catchment & Cannibalization Findings:** Only `97` pings (`9.7%`) fall within a `500.0 m` store catchment (`49` pings / `9.0%` conversion at **Store A - 5th Ave** vs. `48` pings / `10.5%` at **Store B - Proposed 6th Ave**), while `402` pings (`40.2%`) lie within `2,500.0 m` of the proposed site (mean distance `1,282.7 m`), signaling potential movement overlap between 5th Ave and 6th Ave.
* **Temporal & Zonal Patterns:** Pedestrian activity concentrates heavily between `06:00` and `21:00` (`94.4%` of pings), led by **Midday** (`11:00–16:00`, `344` pings / `34.4%`), **Morning Commute** (`06:00–10:00`, `316` pings / `31.6%`, peaking at `10:00` with `72` pings and `08:00` with `68` pings), and **Evening Rush** (`17:00–21:00`, `284` pings / `28.4%`), split across **Flatiron Retail District** (`536` pings / `53.6%`) and **Midtown South Commercial** (`464` pings / `46.4%`).
* **Visual Analytics:** Delivered an interactive Power BI dashboard (`Mobility_Data`) with KPI cards, a spatial footprint plot, existing-versus-proposed store comparisons, hourly/time-period charts, zoning breakdowns, and slicers for store status, zone, time period, and catchment status.

## Recommendations

* **Conditional Evaluation for Store B (Proposed 6th Ave):** Proceed with site evaluation only after verifying origin-destination (O-D) device trajectories between 5th Ave and 6th Ave; despite a slightly higher `500.0 m` catchment share (`10.5%` vs. `9.0%`), corridor overlap could cannibalize existing **Store A - 5th Ave** traffic rather than generate net-new demand.
* **Enforce a 500-Meter Catchment Filter:** Use `is_within_catchment == True` (`<= 500.0 m`) as a baseline filter in site-viability and revenue models so pass-by city movement (`90.3%` of pings) does not inflate projected store walk-ins.
* **Align Staffing & Operations with Peak Windows:** Schedule peak staffing, prep, and inventory replenishment around morning and midday demand surges (`07:00–10:00` and `12:00–14:00`), while tailoring offerings to office/transit commuters in **Midtown South Commercial** and retail/evening shoppers in **Flatiron Retail District**.
* **Expand Multi-Day & Trajectory Tracking:** Extend data collection beyond a single day and track multi-ping device paths over time to distinguish true repeat cannibalization from independent corridor visits.
