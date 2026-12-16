[README.md](https://github.com/user-attachments/files/36453569/README.md)
# Weather Trend Forecasting

Tech assessment for the PM Accelerator AI Engineer internship.
Author: **Etonam Isaac Houndjo**

## Project overview

This project analyzes the [Global Weather Repository](https://www.kaggle.com/datasets/nelgiriyewithana/global-weather-repository)
dataset from Kaggle. It contains daily weather readings for capital cities around the world, with more than 40
features (temperature, wind, precipitation, humidity, air quality, etc.).

The goal is to forecast future temperature trends and to study the data with both basic and advanced techniques.
I completed the **advanced assessment** (which also covers all basic requirements).

## Repository content

| File | Description |
|------|-------------|
| `weather_trend_forecasting.ipynb` | Main notebook with all the code, charts and explanations |
| `requirements.txt` | Python packages needed |
| `README.md` | This file |

## How to run

### Option 1: Google Colab (recommended)

1. Open `weather_trend_forecasting.ipynb` in Google Colab.
2. Click **Runtime > Run all**.

The notebook downloads the dataset directly from Kaggle with `kagglehub`, so it always uses the latest version.
No manual download is needed. If Kaggle asks for authentication, add `KAGGLE_USERNAME` and `KAGGLE_KEY` in the
Colab secrets (key icon on the left panel).

### Option 2: Local

```bash
git clone <repository-url>
cd <repository-folder>
pip install -r requirements.txt
jupyter notebook weather_trend_forecasting.ipynb
```

## Methodology

### 1. Data cleaning and preprocessing
- Converted `last_updated` to datetime and removed duplicated readings.
- Dropped imperial unit columns (they repeat the metric ones).
- Replaced physically impossible values (for example wind above 410 km/h, pressure outside 870 to 1085 hPa,
  negative pollutant values) with missing values.
- Filled missing values with the median of the same city, then the global median.
- Counted outliers with the IQR rule but kept them, since extreme weather is real and is studied separately.
- Built a `continent` column from the timezone, plus month, year and hemisphere.
- Standardized the numeric features (StandardScaler) for distance-based methods.

### 2. Exploratory data analysis
- Distributions of temperature and precipitation.
- Daily global trends, monthly cycles by hemisphere.
- Correlation matrix and scatter plots (temperature vs latitude, humidity).
- Most frequent weather conditions.

### 3. Anomaly detection
- **Isolation Forest** on all scaled weather variables (multivariate).
- **Z-score by city and month** on temperature (unusual value for that place and season).
- Comparison of the two methods and of anomalies by continent.

### 4. Forecasting
Target: global average daily temperature, built from `last_updated` with the cities that report regularly, after
removing days with data errors. The last 30 days are kept as the test set.

| Model | Idea |
|-------|------|
| Naive | Repeats the last known value (baseline) |
| Seasonal naive | Same day one year before (baseline) |
| ARIMA + Fourier terms | ARIMA(1,1,1) with sine/cosine terms for the yearly cycle |
| Prophet | Trend + yearly seasonality |
| Random Forest | Regression on lag features (30 and 365 days) and day of year |
| Ensemble (average) | Mean of the three models |
| Ensemble (weighted) | Weights = 1 / MAE measured on a separate validation period |

Metrics: MAE, RMSE, MAPE and R². The final ensemble is retrained on the full series to forecast the next 30 days.

### 5. Advanced analyses
- **Climate analysis:** monthly temperature by continent, comparison of full years, monthly temperature anomalies,
  variability by continent.
- **Environmental impact:** Spearman correlation between pollutants (CO, O3, NO2, SO2, PM2.5, PM10) and weather,
  PM2.5 vs wind speed, unhealthy air by continent.
- **Feature importance:** three techniques compared (Spearman correlation, Random Forest importance,
  permutation importance) to explain temperature.
- **Spatial analysis:** world maps of temperature, precipitation and PM2.5, profile by latitude band.
- **Geographical patterns:** summary by continent, hottest, coldest and rainiest countries.

## Results

Run on dataset version 1105 (170,732 readings, 286 cities, May 2024 to October 2026).

**Data quality.** A few impossible values were removed (pressure, wind, pollutants). The z-score analysis also showed
days where many cities have wrong readings at the same time (104 cities on 2026-08-17). These days were removed from
the time series before forecasting, and only the 183 cities that report on at least 90% of the days were kept.

**Forecasting (test period: last 30 days, 2026-09-12 to 2026-10-11)**

| Model | MAE (°C) | RMSE (°C) | MAPE (%) |
|-------|---------:|----------:|---------:|
| Random Forest | 0.278 | 0.354 | 1.33 |
| ARIMA + Fourier | 0.310 | 0.405 | 1.47 |
| Ensemble (weighted) | 0.387 | 0.470 | 1.85 |
| Ensemble (average) | 0.393 | 0.475 | 1.87 |
| Prophet | 0.779 | 0.940 | 3.72 |
| Naive | 1.004 | 1.153 | 4.82 |
| Seasonal naive | 1.168 | 1.310 | 5.47 |

- Random Forest and ARIMA use the recent level of the series and adapt to the current year. Prophet and the seasonal
  naive baseline mostly copy past years: autumn 2026 is milder than 2024 and 2025, so they predict too much cooling.
- The ensembles beat Prophet and the baselines but not the best single model, because their weights were learned on
  a validation period where Prophet was still good. A rolling backtest would give more stable weights.

**Other findings**

- **Anomalies:** Isolation Forest flags 1% of readings, mostly pollution peaks (PM2.5 about five times the normal
  level) and storm conditions. Oceania and Asia have the highest share.
- **Air quality:** ozone increases with UV and temperature and decreases with humidity. Particles (PM2.5, PM10) go
  down with rain, humidity and wind (median PM2.5 is about 2.6 times lower with strong wind than with calm air).
  Asia has the most polluted air, Oceania the cleanest.
- **Feature importance:** latitude is by far the main driver of temperature, followed by the season, pressure and UV
  index (Random Forest R² = 0.95 on unseen data).
- **Geography:** the hemispheres have opposite seasons; Europe and Asia have the strongest seasonal swings. The
  warmest band is 20 to 30° North (hot deserts), the wettest is 0 to 10° North, and the driest bands match the
  subtropical dry belts.

## Demo video

[Watch the demo video (Google Drive)](https://drive.google.com/file/d/1580V7eGQGSAMbcLMJMuv-YbfO2iaOO9w/view?usp=sharing)

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, Plotly, scikit-learn, statsmodels, Prophet, kagglehub, Google Colab.
