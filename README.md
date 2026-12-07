# Time Series Smoothing & Forecasting (MA, EMA, DEMA, TEMA)

A comparative study of moving average smoothing algorithms applied to stationary and non-stationary time series datasets.

## Overview
This repository explores the behavior, lag characteristics, and forecasting accuracy of four smoothing models:
* **MA** (Simple Moving Average)
* **EMA** (Exponential Moving Average)
* **DEMA** (Double Exponential Moving Average)
* **TEMA** (Triple Exponential Moving Average)

## Datasets
Located in the `data/` directory:
1. `mean-monthly-air-temperature-deg.csv` — Stationary series representing monthly average temperatures in Nottingham Castle.
2. `international-airline-passengers.csv` — Non-stationary series showing upward trend and seasonality in monthly airline passenger totals.

## Key Results

| Dataset Type | Best Model | Optimal Window (`n`) | RMSE | MAE |
| :--- | :---: | :---: | :---: | :---: |
| **Stationary** (Temperature) | DEMA | 17 | 8.3411 | 7.4404 |
| **Non-Stationary** (Passengers) | TEMA | 9 | 78.1496 | 64.3108 |

## Repository Structure
* `time_series_moving_averages_ipynb_.ipynb` — Jupyter Notebook with full analysis, visualizations, and model evaluation.
* `data/` — Folder containing the raw CSV datasets.
* `requirements.txt` — List of required Python libraries.

## How to Run
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Open `time_series_moving_averages_ipynb_.ipynb` in Jupyter Notebook, VS Code, or Google Colab.
