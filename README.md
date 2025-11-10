Global Car Market  Dashboard

Objective
To analyze global car market data and forecast future trends in used car prices, sales demand, and fuel preferences based on economic indicators, vehicle specs, and regional trends.
Predictive analytics project to forecast used car prices and demand trends across multiple countries using machine learning and economic indicators.
Project Overview

This project combines:
Descriptive analytics → Understand market trends
Diagnostic analytics → Why are prices rising/falling?
Predictive analytics → Forecast car prices and demand
Prescriptive analytics → Recommend strategies for pricing and inventory

Project Objective:
- Predict used car prices using machine learning (XGBoost)
- Forecast global car sales trends using Prophet
- Build an interactive dashboard in Power BI/Tableau
- Provide actionable business insights

Datasets:
- [Used Car Data (Kaggle)](https://www.kaggle.com/datasets/austinreese/craigslist-carstrucks-data)
- [World Bank GDP Data](https://data.worldbank.org/indicator/NY.GDP.PCAP.CD)
- [Fuel Price Data](https://www.kaggle.com/datasets/anderas/energy-prices-by-country)

 Project Structure:
- `data/` : datasets (or instructions to download)
- `notebooks/` : Jupyter/Colab notebooks for preprocessing, EDA, modeling, forecasting
- `dashboard/` : Power BI / Tableau dashboard files
- `scripts/` : Optional helper scripts for data merging / cleaning
- `requirements.txt` : Python dependencies

Predictive Modeling:
Goal: Predict used car prices and future demand per region.

Models to include:
XGBoost / Random Forest Regressor → Predict used car prices
Prophet / ARIMA → Forecast price trends or sales demand
Clustering (K-Means) → Group countries or brands by similarity (e.g., luxury vs economy markets)

Target Variables:
Predicted_Price
Predicted_Sales_Volume
Evaluation Metrics:
MAE, RMSE, R² for regression
MAPE for forecasting accuracy

Highlights:

Predictive modeling with XGBoost
Sales forecasting with Prophet
EDA and visualization
Interactive dashboard for business insights


