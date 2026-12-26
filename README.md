# E-commerce Sales Pipeline

End-to-end data cleaning and SQL analysis pipeline built in Google Colab with Python, pandas, and SQLite.

## What it does
- Generates 512 synthetic e-commerce order rows with realistic data issues (duplicate IDs, mixed date formats, missing cities, comma decimal prices, negative quantities).
- Cleans and normalizes the dataset with pandas (order_date to ISO format, standardized city names, float prices, filtered invalid quantities).
- Loads normalized products and orders tables into SQLite.
- Runs 4 analytical SQL queries using CTEs, JOINs, and window functions (LAG, RANK):
  1. Monthly net revenue and month-over-month difference
  2. Product revenue ranking
  3. Return rate by category
  4. Top 5 customers by completed spend

## Run
Open ecommerce_sales_pipeline.ipynb in Google Colab and run the cell.
