# Retail Intelligence Platform

An end-to-end retail analytics and sales forecasting application built with Python, MySQL 8.0, and Streamlit. The project combines ETL processing, SQL-based business analysis, an executive KPI dashboard, and machine-learning-based forecasting.

## Overview

The platform processes retail data, stores it in MySQL, and presents business performance through an interactive Streamlit dashboard. It is designed to help explore revenue, order activity, product and category performance, geographic trends, and forecast outputs.

## Core capabilities

- Python ETL and data processing using Pandas and NumPy.
- MySQL 8.0 relational database with four main tables.
- Ten analytical SQL queries for business reporting.
- Six executive KPIs: Total Revenue, Total Orders, Average Order Value, Units Sold, Growth Percentage, and Forecast Revenue.
- Interactive filtering by date, category, and city.
- Product search and drilldown, plus Advanced Filters and Global Search.
- Random Forest Regression forecasting with lag, rolling-statistic, and time-based features.
- Chronological train-test splitting and recursive multi-step forecasting.

## Architecture

```text
Retail data
   |
   v
Python ETL (Pandas / NumPy)
   |
   v
MySQL 8.0 database
   |-----------------------|
   v                       v
SQL business analysis   Random Forest forecasting
   |                       |
   +-----------+-----------+
               v
      Streamlit dashboard
       (KPIs / filters / charts)
```

## Technology stack

- Python
- MySQL 8.0 and SQL
- Pandas and NumPy
- Scikit-learn — Random Forest Regression
- Streamlit
- Plotly and Matplotlib

**Power BI is not part of the final published implementation described here.** The interactive dashboard in this repository is built with Streamlit.

## Forecasting methodology

The final forecasting implementation uses Random Forest Regression. Its features include historical lag values, rolling statistical features, and time-based variables. The model uses a chronological train-test split and recursive multi-step forecasting.

### Evaluation figures — confirm target and units before publication

The technical audit's `model_metrics.json` reports:

| Metric | Audit result |
|---|---:|
| R² | 0.409 |
| MAE | 11,718.11 |
| RMSE | 12,073.46 |

A dashboard screenshot separately displays R² ≈ 0.41, MAE = 66 units (17.1%), and RMSE = 68 units (17.6%). These MAE/RMSE values appear to use a different target scale or unit from the audit figures. They are not presented as interchangeable results here. Confirm the target variable and units before retaining both sets in the public README.

The audit metrics are based on 19 training days and a five-day chronological test split, so they should be interpreted as a limited project evaluation.

## Existing dashboard visuals

### Top products by revenue

![Top products](top_products.png)

### Category revenue

![Category revenue](category_revenue.png)

### Sales forecast

![Sales forecast](sales_forecast.png)

Other chart assets in the repository include city revenue, daily revenue, and payment methods.

### Dashboard overview

<p align="center">
  <img src="assets/screenshots/01-executive-dashboard.webp" width="640" alt="Retail Intelligence executive dashboard" />
</p>

<p align="center">
  <img src="assets/screenshots/03-forecast-analytics.webp" width="640" alt="Retail sales forecasting analytics and model evaluation" />
</p>

## Repository structure

```text
.
├── config.py
├── pipeline.py
├── retail_platform.py
├── sales_forecast.py
├── model_metrics.json
├── requirements.txt
├── .env.example
├── sql/
└── tests/
```

## Setup requirements

The application requires Python dependencies, an available MySQL 8.0 database, the required database tables and retail data, and a correctly configured local `.env` file. The original dataset is not included as a CSV or Excel file in this repository, so cloning the repository alone does not provide a complete ready-to-run environment.

1. Clone the repository:
   ```bash
   git clone https://github.com/AditiGem/retail-intelligence-platform.git
   cd retail-intelligence-platform
   ```
2. Create and activate a virtual environment.
3. Install dependencies with `pip install -r requirements.txt`.
4. Create `.env` from `.env.example` and configure the MySQL connection. Do not commit credentials.
5. Provision the database, create the required tables, and load the project data using the project's database workflow.
6. Launch the Streamlit entry point after completing the database configuration. (The exact command remains to be checked against the current source.)

## Limitations

- The source dataset is not bundled as a standalone CSV/Excel file.
- A separate Power BI report is not part of this published implementation.
- The target variable/units behind the two sets of displayed MAE/RMSE figures need reconciliation before both are described as model results.
- Model evaluation uses a short five-day test window.

## Author

**AditiGem** — [GitHub](https://github.com/AditiGem)
