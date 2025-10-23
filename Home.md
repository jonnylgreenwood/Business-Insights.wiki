# Welcome to the Forecast-Accuracy-Analysis Wiki
[Code](https://github.com/jonnylgreenwood/Forecast-Accuracy-Analysis)

[Power BI](https://app.powerbi.com/view?r=eyJrIjoiOGNiYzk1MDItMWUwMS00MDhkLWIzOWItNzE0ZDNmNjkzZDZkIiwidCI6IjczYTViZmNkLTE5OGMtNGE3MS05NjhiLWJiYTY5NGI1ZGM5ZSJ9)

This project is a personal initiative, where I wanted to test my end-to-end capabilities across **data analytics, engineering, and visualisation**. It not only about technical execution, but also documentation, project management, and professional standards.

I used the [Walmart retail, M5 Forecasting - Accuracy](https://www.kaggle.com/competitions/m5-forecasting-accuracy/data) dataset for this, which is freely available online for anyone to download.

## Objective
Before starting, I defined clear goals for what I wanted to build and learn:

1. 

2. **Data Pipeline**

   To design a fully traceable, scalable, and repeatable data pipeline covering all key ETL layers:
   * **L0: Raw data ingestion** — stored exactly as received to maintain source integrity.
   * **L1: Data standardisation and reshaping** — cleansing, normalising, and preparing for relational modelling.
   * **L2: Curated, analysis-ready data** — optimised for reporting, forecasting, and scenario analysis.
3. **Dashboarding & Analysis**

    To deliver a Power BI dashboard offering multiple analytical perspectives:
    * **Executive views:** high-level summaries of **sales and forecast performance**.
    * **Analyst views:** **root cause analysis, forecast bias evaluation, and data validation.**
    * **Data quality views:** checks against known “truths” to verify accuracy after transformation (the “red-faced test”).
    * **Use best practices** (star scheme, one-to-many relationships, surrogate keys, calendar table, visualisation and UX)
4. **Skills & Tools**

    To apply a broad technical toolkit, including:
    * SQL
      * CTE, SELECT, FROM, JOIN (INNER, LEFT, RIGHT, FULL), CROSS JOIN, UNION, UNION ALL, CASE WHEN, GROUP BY, ORDER BY, HAVING, DISTINCT, WHERE, BETWEEN, IN, LIKE, ISNULL, COALESCE, EXTRACT, DATEADD, DATEDIFF, MAKE_DATE, CAST, ROUND, PERCENTILE_CONT, ROW_NUMBER, WINDOW FUNCTIONS (PARTITION BY, ORDER BY), CREATE OR REPLACE TABLE, INSERT INTO, ALTER TABLE, DROP TABLE, JOINED ALIASES, SUBQUERIES, AGGREGATE FUNCTIONS (SUM, AVG, COUNT, MIN, MAX), TEMP TABLES, VIEW CREATION, UNPIVOT / PIVOT, CASE LOGIC, SELF JOINS, and others
    * Python
      * pandas, numpy, duckdb, os, pathlib, pyarrow, fastparquet, jupyter
    * Alteryx
    * Power BI
      * Service, DAX, M code
    * Excel
    * Statistical Analysis
5. Guiding Principles
    * Keep it documented, traceable, and repeatable
    * Design it to be scalable and professionally structured
    * Project manage independently from start to finish
    * Above all — enjoy the process

**Please use the navigation on the right to explore further pages**

People often ask why I built it this way when it looks more complex than necessary.

The reason is scalability. Once new data sources or logic get added, a layered setup (raw → standardised → curated) makes everything easier to maintain, trace, and expand.
Each layer has a clear purpose, so changes don’t break the whole model, and anyone can follow the flow from raw data to the final dashboard.

# Power BI Reporting
## [Interactive Dashboard on Power BI Service](https://app.powerbi.com/view?r=eyJrIjoiOGNiYzk1MDItMWUwMS00MDhkLWIzOWItNzE0ZDNmNjkzZDZkIiwidCI6IjczYTViZmNkLTE5OGMtNGE3MS05NjhiLWJiYTY5NGI1ZGM5ZSJ9)
Sales granularity (date_key, store_key, item_key)
## Commentary
### Sales Overview
![Sales Overview](https://raw.githubusercontent.com/jonnylgreenwood/Forecast-Accuracy-Analysis/refs/heads/main/Power%20Bi/Screenshot%202025-10-22%20at%2021.07.52.png)
* Exec view - Overview of sales, split by store and category, performance year over year
### Product Sales Overview
![Product Sales Overview](https://raw.githubusercontent.com/jonnylgreenwood/Forecast-Accuracy-Analysis/refs/heads/main/Power%20Bi/Screenshot%202025-10-22%20at%2020.47.36.png)
* Exec view - Top performing products, average selling price trends
  * Note - Q&A IS supported on the desktop version, allowing questions to be answered in natural language
### Store Sales Overview
![Store Sales Overview](https://raw.githubusercontent.com/jonnylgreenwood/Forecast-Accuracy-Analysis/refs/heads/main/Power%20Bi/Screenshot%202025-10-22%20at%2021.08.18.png)
* Exec view - Top performing stores, average selling price trends and further detail
### Sales vs Target
![Sales vs Target](https://raw.githubusercontent.com/jonnylgreenwood/Forecast-Accuracy-Analysis/refs/heads/main/Power%20Bi/Screenshot%202025-10-22%20at%2020.47.50.png)
* Exex / Analyst view - BIAS, common periods can be selected on the fly.
  * Observation - Clicking on CA_1 shows demand consistently overconsumes against the forecast, due to higher CY growth than anticipated
    * Suggestion to root cause growth (increased store capacity, changes in area etc) and adjust forecast accordingly (is it a STAT adjustment or a MARKET INTELLIGENCE adjustment?)
### Forecast Sim
![Forecast Sim](https://raw.githubusercontent.com/jonnylgreenwood/Forecast-Accuracy-Analysis/refs/heads/main/Power%20Bi/Screenshot%202025-10-22%20at%2020.47.54.png)
* Analyst view - How do different forecast simulations track against demand? What is the BIAS, BIAS % and MAPE generated? What happens to these forecasts further out? Is that reliable for logistics, manufacturing etc
### Sales Volatility
![Sales Volatility](https://raw.githubusercontent.com/jonnylgreenwood/Forecast-Accuracy-Analysis/refs/heads/main/Power%20Bi/Screenshot%202025-10-22%20at%2020.47.58.png)
* Analyst view - What products are the most volatile and fluctuate the most from the average? Clicking on these will show unusual ordering in Sales by Week (possible stockouts, seasonal products, alternative product etc). What weeks have a z-score > 2? (Hint, it's Christmas)
### e2e DQ Checks
![e2e DQ Checks](https://raw.githubusercontent.com/jonnylgreenwood/Forecast-Accuracy-Analysis/refs/heads/main/Power%20Bi/Screenshot%202025-10-22%20at%2020.48.01.png)
* Data technician view - Does the data ingested match the data outgested(?). The comparison is truth_value = actual_value, by test, column, table and location. NOTE: FAILs are left in for demo purposes.