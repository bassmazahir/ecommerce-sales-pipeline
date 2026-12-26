# E-commerce Sales Pipeline

End-to-end data cleaning and SQL analysis pipeline built in Google Colab with Python, pandas, and SQLite.

## What it does
- Generates synthetic e-commerce order rows with realistic data issues (duplicate IDs, mixed date formats, missing cities, comma decimal prices, negative quantities).
- Cleans and normalizes the dataset with pandas (order_date to ISO format, standardized city names, float prices, filtered invalid quantities).
- Loads normalized products and orders tables into SQLite.
- Runs 4 analytical SQL queries using CTEs, JOINs, and window functions (LAG, RANK).

## Key Results
- Peak month: 2026-09 with 5773.0 net revenue across 24 completed orders (+2055.3 vs. 2026-08).
- Top product: 27-inch QHD Monitor (Monitors) with 24854.0 net revenue (86 units sold).
- Highest return rate: Monitors at 23.8% (19 returned out of 80 total orders); lowest is Audio at 16.7%.

## Run
Open ecommerce_sales_pipeline.ipynb in Google Colab and run the cell.
