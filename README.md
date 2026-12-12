# AI-Powered Business Intelligence Platform

A Streamlit app for exploring sales data through an executive dashboard, detailed analysis charts, and a simple monthly sales forecast.

## Features

- Login and account registration
- CSV sales data upload and preview
- Dashboard metrics for total sales, profit, orders, and customers
- Product, country, and regional sales charts
- Analysis charts for category sales, profit, customer segments, and sales versus profit
- A basic next-month sales forecast
- CSV download from the dashboard

## Run locally

Python 3.9 or newer is recommended.

Install dependencies and start the app:

```bash
python -m pip install -r requirements.txt
streamlit run app.py
```

Open the local URL printed by Streamlit. Register an account or sign in, upload a CSV from the sidebar, then choose **dashboard**, **analysis**, or **forecasting** from the page navigation.

## Sample data format

Use [data/sample_sales.csv](data/sample_sales.csv) as a working example. CSV files need these columns for all pages:

```text
Order.ID, Order.Date, Customer.ID, Product.Name, Category, Segment, Country, Region, Sales, Profit
```

Use numeric values for **Sales** and **Profit**, and dates such as `2025-01-05` for **Order.Date**. Keep the column names as shown. The dashboard and analysis pages rely on them.

## Project files

- `app.py` — app entry point, sign-in, upload, and data preview
- `auth.py`, `database.py` — password hashing and local SQLite account storage
- `pages/dashboard.py` — summary metrics and sales charts
- `pages/analysis.py` — category, profit, segment, and sales/profit analysis
- `pages/forecasting.py` — linear regression sales forecast
- `data/sample_sales.csv` — example dataset
- `requirements.txt` — Python packages
- `.streamlit/config.toml` — Streamlit theme

The app creates `users.db` automatically when it starts. Local SQLite storage may not persist when a hosted app restarts or rebuilds, so use a managed database for durable production accounts.

## Source acknowledgement

This repository is adapted from [YASWANTHI-DEV/ai-business-intelligence-platform](https://github.com/YASWANTHI-DEV/ai-business-intelligence-platform). The sample dataset here uses the column schema required by the analytics pages.
