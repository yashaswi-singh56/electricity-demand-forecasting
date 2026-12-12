# Electricity Demand Forecasting

Predicts the electricity demand of a region (PJM East, USA), not of one person.

## Data
- PJM Hourly Energy Consumption (Kaggle), 2002-2018
- EIA PJM total demand, 2019-2026 (scaled to PJM East level, an estimate)
- Weather from Open-Meteo (Philadelphia)

## Models
SARIMA, Linear Regression, Random Forest, LSTM

## One hour ahead (new data 2019-2026)
| Model | MAPE |
|---|---|
| Previous-hour guess | 2.44% |
| Linear Regression | 2.13% |
| Random Forest | 1.76% |
| LSTM | 1.24% |

7 days ahead, Random Forest error is about 6-7% (tested with real weather).

## How to run
1. Download PJME_hourly.csv from Kaggle and put it in Google Drive.
2. Add your own EIA API key in Colab Secrets as EIA_KEY.
3. Open the notebook in Colab and run the cells in order.
