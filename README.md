# 🌞 Time Series Solar Power Prediction (ARIMA Model)
## 📘 Project Overview

This project focuses on time series analysis and forecasting of solar power generation using the ARIMA (AutoRegressive Integrated Moving Average) model.
The dataset contains Italy’s total solar generation and energy load data for the year 2016, which is analyzed to predict future solar generation patterns.

## 🧠 Objectives

Understand solar energy generation trends over time.

Perform stationarity checks using the ADF (Augmented Dickey-Fuller) test.

Apply ACF and PACF plots to identify ARIMA parameters.

Build and evaluate an ARIMA model for solar generation forecasting.

Visualize actual vs predicted values to assess model performance.

## 📊 Dataset

File: TimeSeries_TotalSolarGen_and_Load_IT_2016.csv
Columns include: there are three colums named below

utc_timestamp: Date and time of observation (UTC format)

IT_solar_generation: Solar power generated in Italy (in MW)

IT_load_actual: Actual electrical load consumption (in MW)

## ⚙️ Tech Stack

Language: Python 🐍

Libraries:

pandas, numpy — Data handling

matplotlib, seaborn — Visualization

statsmodels — ARIMA modeling and ADF test

scikit-learn — Evaluation metrics

## 🧾 Key Steps

Data Cleaning and Preprocessing

Handling missing values

Checking for stationarity using ADF test

Feature Analysis

Time-based trend visualization

Correlation and seasonality inspection

Model Building (ARIMA)

Identify p, d, q parameters using ACF & PACF plots

Train ARIMA model on training data

Model Evaluation

Forecast on test data

Compare Actual vs Predicted using visualization

## 📈 Results

The ARIMA model effectively captured short-term fluctuations.

Future scope includes using SARIMA, Prophet, or LSTM models for better seasonality and long-term forecasting.

## 💻 How to Run

** Clone the repository:
``` bash
git clone https://github.com/shreyash-jain5/tsa_solarprediction_arima.git

```
** Navigate to the folder:
``` bash
cd tsa_solarprediction_arima
```

** Open the notebook:
```bash
jupyter notebook tsa_project1.ipynb

Run all cells sequentially.
```
## 🧑‍💻 Author

Shreyash Jain
B.Tech (AIML) | AITR Indore
📧 Jainshreyash80@gmail.com



