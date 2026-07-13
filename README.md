# Air Quality Prediction and Analysis for the Indo-Gangetic Plain 🌫️🌍

## 📌 Project Overview
This project presents a comprehensive, data-driven approach to analyzing and predicting Air Quality (specifically PM2.5 levels) across the Indo-Gangetic Plain. Leveraging historical data from Central Pollution Control Board (CPCB) stations from 2017 to 2023, the pipeline combines time-series analysis, unsupervised clustering, and supervised machine learning models to forecast pollution hotspots and understand the meteorological drivers of air quality.

## ✨ Key Features
- **Temporal & Impact Analysis:** Analyzed 6 years of PM2.5 time-series data, mapping long-term trends alongside contextual timelines (Pre-COVID, During COVID, and Post-COVID) to evaluate the impact of lockdowns on air quality.
- **Advanced Preprocessing:** Engineered custom temporal features (diurnal and seasonal weights), applied IQR-based outlier clipping, and handled sensor downtime using robust linear interpolation.
- **Regional Clustering (PCA + K-Means):** Reduced multidimensional weather-pollution correlation data using Principal Component Analysis (PCA) and grouped CPCB stations into distinct micro-climate clusters using K-Means.
- **Geospatial Mapping:** Interactive visualization of localized pollution clusters using `plotly.express` and Mapbox.
- **Predictive Modeling:** Implemented a rigorous chronological train/test split to avoid data leakage and trained multiple regression models (Decision Trees, XGBoost, and Random Forest). 
- **Explainable AI (XAI):** Extracted Feature Importance from the best-performing Random Forest model to determine the leading meteorological variables (e.g., $NO_2$, Relative Humidity) driving PM2.5 in specific regions.

## 📊 Dataset
- **Source:** CPCB (Central Pollution Control Board) stations in the Indo-Gangetic Plain.
- **Timeframe:** 2017 – 2023 (Hourly data resampled for daily/monthly analysis).
- **Features:** 
  - Target: `PM2.5` ($\mu g/m^3$)
  - Meteorological variables: `AT` (Ambient Temp), `BP` (Barometric Pressure), `NO2`, `PM10`, `RF` (Rainfall), `RH` (Relative Humidity), `SR` (Solar Radiation), `WD` (Wind Direction), `WS` (Wind Speed).

## 🧠 Methodology
1. **Data Cleaning:** Removed missing values, interpolated short gaps, and clipped extreme outliers.
2. **Feature Engineering:** Extracted `hour`, `day_of_week`, and `month`, and mapped them to custom domain-specific weights.
3. **Exploratory Data Analysis (EDA):** Visualized seasonal fluctuations and the drastic drop in PM2.5 during the 2020 lockdowns.
4. **Clustering:** Calculated the correlation matrix for each station -> Applied PCA to reduce dimensionality -> Applied K-Means (k=3) to identify regional profiles.
5. **Modeling:** 
   - Training Data: 2017 to Dec 2023.
   - Testing Data: Jan 2024 onwards.
   - Models: `RandomForestRegressor`, `DecisionTreeRegressor`, `XGBRegressor`.
6. **Evaluation:** Compared models using $R^2$ score and generated comparative bar charts across different station clusters.

## 🚀 Results & Insights
- The **Random Forest Regressor** consistently outperformed other models, achieving high test accuracy across multiple regional clusters.
- Clustering successfully grouped monitoring stations with similar pollution dynamics, meaning localized policies can be tailored to specific clusters rather than applying blanket city-wide regulations.
- Feature importance revealed that factors like $NO_2$ levels and specific seasonal time-weights are the most significant predictors of severe PM2.5 spikes.

## 🛠️ Tech Stack
- **Language:** Python
- **Data Manipulation:** Pandas, NumPy
- **Machine Learning:** Scikit-Learn, XGBoost
- **Data Visualization:** Matplotlib, Seaborn, Plotly (Mapbox)

## 💻 How to Run Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/Air-Quality-Prediction-IGP.git
   cd Air-Quality-Prediction-IGP
   ```

2. **Install dependencies:**
   Ensure you have Python 3.8+ installed. 
   ```bash
   pip install -r requirements.txt
   ```
   *(Note: Ensure you have libraries like `pandas`, `numpy`, `scikit-learn`, `xgboost`, `matplotlib`, `seaborn`, and `plotly` installed.)*

3. **Run the Jupyter Notebook:**
   ```bash
   jupyter notebook aq_project_file_with_basic.ipynb
