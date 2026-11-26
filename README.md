# West Bengal Air Quality Analysis & PM2.5 Prediction 🌫️🌏

End-to-end exploratory analysis, meteorological regime clustering, and machine-learning prediction of hourly **PM2.5** across **18 WBPCB / CPCB Continuous Ambient Air Quality Monitoring Stations (CAAQMS)** in West Bengal (**Kolkata, Howrah, Durgapur, Haldia, Barrackpore, and Siliguri**), spanning **2016 – June 2025**.

---

## 📌 Project Overview

Air pollution across eastern India's Indo-Gangetic Plain and industrial corridors exhibits strong seasonal, diurnal, and meteorological dynamics. This project builds a **leakage-free, reproducible data science and forecasting pipeline** on **973,177 hourly station-records** (649,863 quality-controlled PM2.5 hours) from 99 annual WBPCB CSV archives (2015–2024) and 18 multi-block CPCB portal Excel exports (Jan–Jun 2025).

### ✨ Key Highlights
- **Unified Multi-Format Ingestion & Two-Stage Anomaly Handling (Physics QC + Season-Aware Log-IQR):** Parses both hourly CSVs and two-block CPCB `.xlsx` exports; combines **physics-based QC** (analyzer bounds, ≥ 12h flat-line sensor detection, `PM2.5 ≤ 1.1 × PM10` consistency) with **season-grouped `log(1 + x)` residual IQR clipping** fit strictly on the `< 2023` training split (applied only to skewed training predictor features, excluding zero-inflated rainfall `RF`, and never clipping `y_test`) — preserving genuine winter smog spikes that naive global IQR would cap at `152 µg/m³`.
- **Zero Data Leakage:** Enforces a strict chronological split (**Train `< 2023` · Validation `2023` · Test `2024` · Future Hold-out `Jan–Jun 2025`**). Short time-aware interpolation (`≤ 3 h`, inside gaps only) is applied per station to predictor features only — target `PM2.5` is never interpolated.
- **Circular & Cyclical Feature Engineering:** Encodes wind direction into vector components (`WD_sin`, `WD_cos`) for mathematically valid averaging, adds cyclical `hour` and `day-of-year` encodings, and computes past-only 24-hour rolling meteorology (`RF_24h`, `WS_24h`, `RH_24h`, `AT_24h`).
- **Meteorological Regime Clustering:** Groups stations by daily Spearman `PM2.5`–meteorology correlations using median imputation for missing sensors and silhouette-selected K-Means (`k = 2`), visualized via PCA and an interactive Plotly map.
- **Dual Prediction Tasks (Nowcast & +24h Forecast):** Evaluates regularized **Decision Tree**, **Random Forest**, and early-stopped **XGBoost** (both per-station and pooled across all stations) against **Climatology**, **Persistence**, and **24h-Mean** baselines — generalizing even to newly commissioned stations with **zero prior training history**.

---

## 📂 Repository Structure

```text
Air-Quality-project/
├── wb_aqi_analysis_prediction.ipynb     # Main executed Jupyter Notebook (all tables & 15 plots embedded)
├── requirements.txt                     # Python dependencies
├── data/
│   └── stations.csv                     # Metadata & coordinates for all 18 WBPCB stations
└── results/
    ├── clean_hourly_west_bengal.csv.gz  # Merged, quality-controlled hourly dataset (2016–Jun 2025)
    ├── station_clusters.csv             # Cluster assignments & mean PM2.5 per station
    ├── station_cluster_map.html         # Interactive Plotly map of West Bengal stations
    ├── taskA_per_station_results.csv    # Per-station Nowcast metrics (Train / Val / Test)
    ├── pooled_model_results.csv         # Pooled Nowcast & +24h Forecast metrics (2023 / 2024 / 2025)
    ├── pooled_per_station_test.csv      # Per-station test breakdown of pooled XGBoost
    ├── permutation_importance.csv       # Test-set permutation feature importances (Δ RMSE)
    └── figures/                         # All 15 high-resolution figures (PNG)
```

---

## 📊 Key Exploratory & Preprocessing Findings

### 0. Anomaly Handling Ablation: Naive Global IQR vs. Season-Grouped `log(1 + x)` Residual IQR
Standard global `1.5 × IQR` clipping fails on skewed environmental data: it caps `PM2.5` at **152.0 µg/m³** (erasing **48.6%** of Very Poor/Severe `> 120 µg/m³` hours and **100% of Severe `> 250 µg/m³` smog episodes**) and wipes all **40,347 rainy hours** to `0.0 mm` (`Q1 = Q3 = 0`). Instead, pairing physics-based QC with **station × month `log(1 + x)` residual IQR** (fit strictly on `< 2023` training data, excluding zero-inflated `RF`, and never touching `y_test`) adapts dynamically across seasons and cuts severe-smog (`> 150 µg/m³`) prediction error while keeping real extremes intact:

![IQR Ablation](results/figures/01b_iqr_ablation.png)

### 1. Long-Term Trends & COVID-19 Impact (11 Long-Record Stations)
Across the 11 core stations with ≥ 5 years of high-coverage data, mean `PM2.5` declined from **68.9 µg/m³** (Pre-COVID, 2017–Mar 2020) to **51.0 µg/m³** (During COVID) and **49.0 µg/m³** (Post-COVID, 2022–2024), though annual averages at every station remain above India's annual NAAQS (40 µg/m³) and the WHO guideline (5 µg/m³).

![Daily Trends](results/figures/02_daily_trends.png)

Comparing the exact **national lockdown window (25 Mar – 31 May 2020)** against the **same calendar dates in 2018–2019** (isolating lockdown impacts from seasonal warming) shows an average **33.6% drop in PM2.5**, **37.1% drop in PM10**, and **32.4% drop in NO₂**:

![Lockdown Change](results/figures/04_lockdown_change.png)

### 2. Seasonality, Diurnal Inversion & City Comparison
`PM2.5` peaks sharply in **Winter (Nov–Feb)** and drops to clean levels during the **Monsoon (Jun–Sep)** washout. Diurnally, concentrations peak during **late night and early morning** due to nocturnal boundary-layer inversion and reach their minimum in early afternoon.

![Seasonality, Diurnal Cycle, and City Comparison](results/figures/05_seasonality_diurnal_city.png)

### 3. Station Clustering (`k = 2` via Silhouette Score)
Clustering stations by their daily Spearman `PM2.5`–meteorology sensitivity cleanly separates:
- **Cluster 0:** Urban Kolkata, Howrah, and Siliguri stations (12 stations).
- **Cluster 1:** Industrial, coastal, and peri-urban stations — Durgapur, Haldia, and Barrackpore (4 stations).

![Station Clusters](results/figures/07_clusters.png)

---

## 🤖 Predictive Modeling Results

Models were trained on `< 2023`, tuned/early-stopped on `2023`, and evaluated strictly out-of-sample on **2024 (`test`)** and **Jan–Jun 2025 (`holdout_2025`)**:

| Task & Model | 2024 Test RMSE (µg/m³) | 2024 Test $R^2$ | Jan–Jun 2025 Hold-out RMSE | Jan–Jun 2025 Hold-out $R^2$ |
|---|---:|---:|---:|---:|
| **Per-Station Task A (11-station avg)** — Climatology baseline | 27.01 | 0.369 | — | — |
| **Per-Station Task A (11-station avg)** — Decision Tree | 26.35 | 0.463 | — | — |
| **Per-Station Task A (11-station avg)** — Random Forest | 22.31 | 0.614 | — | — |
| **Per-Station Task A (11-station avg)** — **XGBoost** | **22.17** | **0.622** | — | — |
| **Pooled Task A (Nowcast, all stations)** — Climatology baseline | 31.30 | 0.462 | 29.00 | 0.286 |
| **Pooled Task A** — XGBoost *(meteorology + time only)* | 28.45 | 0.555 | 24.75 | 0.480 |
| **Pooled Task A** — **XGBoost** *(meteo + gaseous co-pollutants)* | **27.51** | **0.584** | **24.04** | **0.509** |
| **Pooled Task B (+24h Forecast)** — Persistence baseline | 25.25 | 0.645 | 21.83 | 0.592 |
| **Pooled Task B (+24h Forecast)** — 24h-Mean baseline | 26.34 | 0.611 | 21.81 | 0.592 |
| **Pooled Task B (+24h Forecast)** — Decision Tree | 23.53 | 0.692 | 20.63 | 0.636 |
| **Pooled Task B (+24h Forecast)** — **Random Forest** | **22.27** | **0.724** | 19.40 | 0.678 |
| **Pooled Task B (+24h Forecast)** — **XGBoost** | **22.30** | **0.723** | **19.24** | **0.683** |

![Pooled Model RMSE](results/figures/10_pooled_rmse.png)

### Predicted vs. Observed Time Series & AQI Category Accuracy
- **Unseen-Station Generalization:** Pooled XGBoost achieves strong +24h forecast skill even at stations with **no pre-2024 training data**, including Priyambada Housing Estate Haldia ($R^2 = 0.736$), Botanical Garden Howrah ($R^2 = 0.703$), SVSPA Barrackpore ($R^2 = 0.668$), and PCBL Durgapur ($R^2 = 0.619$).
- **Indian National AQI Category Accuracy:** Daily +24h forecasts classify days into the exact 6-class CPCB AQI bucket with **72.1% accuracy** (and almost all remaining errors land in an adjacent bucket).

![Predicted vs Observed Time Series](results/figures/12_pred_vs_obs_timeseries.png)

### Explainable AI — Test-Set Permutation Importance
Permutation importance ($\Delta\text{RMSE}$ on 2024 test data) shows seasonality (`doy_cos`, `doy_sin`), combustion co-pollutants (`CO`, `Benzene`), spatial location (`latitude`), diurnal phase (`hour_sin`, `hour_cos`), and 24-hour meteorology (`RH_24h`, `WS_24h`, `AT_24h`) drive same-hour estimation, while recent `PM2.5` lags and rolling means lead +24h forecasting. Retraining Task A XGBoost on just the **top 12 features** slightly improves test accuracy (**RMSE `27.46`**, **$R^2 = 0.586`** vs. `27.51` / `0.584` with all 29 features).

![Permutation Importance](results/figures/15_permutation_importance.png)

---

## 💻 How to Run Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com/RishikaKumari23/Air-Quality-project.git
   cd Air-Quality-project
   ```

2. **Install dependencies (Python 3.10+):**
   ```bash
   pip install -r requirements.txt
   ```

3. **Explore or Re-run the Notebook:**
   - Open `wb_aqi_analysis_prediction.ipynb` directly in Jupyter Lab or VS Code — all tables and plots are pre-rendered, and `results/clean_hourly_west_bengal.csv.gz` contains the full cleaned hourly table.
   - To re-run raw ingestion from scratch, place the WBPCB hourly `.csv` and CPCB `.xlsx` station files inside `data/raw/` and run all cells:
   ```bash
   jupyter lab wb_aqi_analysis_prediction.ipynb
   ```
