# Financial Analytics & Risk Modeling (FACCA)

Financial data pipeline, quantitative risk analysis, and portfolio analytics using Snowflake SQL and Python across Indian equities (`ADANIPORTS`, `INFY`, `SIEMENS`, `SUNPHARMA`, `TECHM`), the `NSEI` index, and `XRP_USD`.

## Project Structure

- `all_prices.csv` — Raw OHLCV market price dataset across 7 instruments.
- `Snowflake.sql` — Snowflake SQL queries for data cleaning, log returns, descriptive statistics, correlation matrix, Value at Risk (VaR), Expected Credit Loss (ECL), beta, rolling volatility, and anomaly detection.
- `Financial_Analytics_Project.ipynb` — Python notebook for analysis and visualizations.
- `AmishaVermaFACCA.pdf` — Project report.
- `Output/Tables/` — Exported `.csv` result tables generated from `Snowflake.sql`.
- `Output/Graphs/` — Generated charts:
  - `base100_price_chart.png`
  - `candlestick_chart.png`
  - `correlation_heatmap.png`
  - `portfolio_optimization.png`
  - `rolling_volatility.png`

## Key Analyses Covered

- **Data Alignment & Cleaning:** Aligned all 7 instruments to 742 common trading dates (`clean_prices.csv`).
- **Return & Risk Metrics:** Daily log returns, skewness, excess kurtosis, and 3-sigma anomaly detection.
- **Value at Risk (95%):** 1-day and 8-day Historical and Parametric VaR (₹1,000,000 portfolio).
- **Credit Risk:** Expected Credit Loss (ECL) and stressed ECL modeling.
- **Portfolio & Market Risk:** Annualized return/volatility, daily covariance matrix, 30-day rolling volatility, and stock beta vs. `NSEI`.
