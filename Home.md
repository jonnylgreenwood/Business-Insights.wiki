# Welcome to the Forecast-Accuracy-Analysis Wiki
[Code](https://github.com/jonnylgreenwood/Forecast-Accuracy-Analysis)

[Power BI](https://app.powerbi.com/view?r=eyJrIjoiOGNiYzk1MDItMWUwMS00MDhkLWIzOWItNzE0ZDNmNjkzZDZkIiwidCI6IjczYTViZmNkLTE5OGMtNGE3MS05NjhiLWJiYTY5NGI1ZGM5ZSJ9)

This project is a personal initiative designed to demonstrate my end-to-end capabilities across **data analytics, engineering, and visualization**. It not only about technical execution, but also documentation, project management, and professional standards.

I used the [Walmart retail, M5 Forecasting - Accuracy](https://www.kaggle.com/competitions/m5-forecasting-accuracy/data) dataset for this, which is freely available online for anyone to download. While forecasting models were created, the main objective was to analyze and measure forecast performance — highlighting where the a forecast performs strongly, where it underperforms, and what drives those differences.

The output was a 72 million row dasboard that doesn't have performance issues

## Objective
Before starting, I defined clear goals for what I wanted to build and learn:

1. **Data Pipeline**

   To design a fully traceable, scalable, and repeatable data pipeline covering all key ETL layers:
   * **L0: Raw data ingestion** — stored exactly as received to maintain source integrity.
   * **L1: Data standardization and reshaping** — cleansing, normalizing, and preparing for relational modeling.
   * **L2: Curated, analysis-ready data** — optimized for reporting, forecasting, and scenario analysis.
2. **Dashboarding & Analysis**

    To deliver a Power BI dashboard offering multiple analytical perspectives:
    * **Executive views:** high-level summaries of **sales and forecast performance**.
    * **Analyst views:** r**oot cause analysis, forecast bias evaluation, and data validation.**
    * **Data quality views:** checks against known “truths” to verify accuracy after transformation (the “red-faced test”).
    * **Use best practicies** (star scheme, one-to-many relationships, surrogate keys, calendar table, visualisation and UX)
3. **Skills & Tools**

    To apply a broad technical toolkit including:
    * SQL
      * CTE, SELECT, FROM, JOIN (INNER, LEFT, RIGHT, FULL), CROSS JOIN, UNION, UNION ALL, CASE WHEN, GROUP BY, ORDER BY, HAVING, DISTINCT, WHERE, BETWEEN, IN, LIKE, ISNULL, COALESCE, EXTRACT, DATEADD, DATEDIFF, MAKE_DATE, CAST, ROUND, PERCENTILE_CONT, ROW_NUMBER, WINDOW FUNCTIONS (PARTITION BY, ORDER BY), CREATE OR REPLACE TABLE, INSERT INTO, ALTER TABLE, DROP TABLE, JOINED ALIASES, SUBQUERIES, AGGREGATE FUNCTIONS (SUM, AVG, COUNT, MIN, MAX), TEMP TABLES, VIEW CREATION, UNPIVOT / PIVOT, CASE LOGIC, SELF JOINS, and others
    * Python
      * pandas, numpy, duckdb, os, pathlib, pyarrow, fastparquet, jupyter
    * Alteryx
    * Power BI
      * Service, DAX, M code
    * Excel
4. Guiding Principles
    * Keep it documented, traceable, and repeatable
    * Design it to be scalable and professionally structured
    * Project manage independently from start to finish
    * Above all — enjoy the process

**Please use the navigation on the right to explore further pages**

A common question is, “Why take this layered, structured approach? Doesn’t it add unnecessary complexity?”

At first glance, yes; building out L0–L2 databases, staging logic, and modular transformations can seem like overkill. But as dashboards and data ecosystems mature, maintainability, scalability, and data integrity become the true differentiators of professional solutions.

Without a structured architecture, even minor schema changes, additional data sources, or refresh logic adjustments can lead to broken queries, duplicated logic, and inconsistent results across reports. By investing in a clear pipeline — separating raw, standardized, and curated layers — you create a foundation that’s:

* Traceable: every number can be followed back to its raw source.
* Repeatable: processes can be rerun automatically without manual rework.
* Extensible: new data sources, forecasts, or regions can be integrated without rewriting large parts of the model.
* Auditable: transformations are transparent and testable, passing what I call the “red-faced test” — you can confidently explain every figure.
* Optimized: pre-aggregations and clean relationships mean the report performs quickly, even at enterprise scale.

In short, the goal wasn’t just to build a working dashboard, but to demonstrate how a scalable analytics framework should be designed, and one that can evolve with growing data volumes, new business questions, and ongoing data governance requirements.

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
  * Note - Q&A IS supported on desktop version, allowing questions to be answered in natural language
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
* Analyst view - How do different forecast simulations track against demand? What is the BIAS, BIAS % and MAPE generated? What happens to these forecasts further out? Is that reliable for logistics, manurfacturing etc
### Sales Volatility
![Sales Volatility](https://raw.githubusercontent.com/jonnylgreenwood/Forecast-Accuracy-Analysis/refs/heads/main/Power%20Bi/Screenshot%202025-10-22%20at%2020.47.58.png)
* Analyst view - What products are the most volatile and flucuate the most from the average? Clicking on these will show unusual ordering in Sales by Week (possible stock outs, seasonal products, alternative product etc). What weeks have a z-score > 2? (hint, it's christmas)
### e2e DQ Checks
![e2e DQ Checks](https://raw.githubusercontent.com/jonnylgreenwood/Forecast-Accuracy-Analysis/refs/heads/main/Power%20Bi/Screenshot%202025-10-22%20at%2020.48.01.png)
* Data technician view - Does the data ingested match the data outgested(?). The comparison is truth_value = actual_value, by test, column, table and location. NOTE: FAILs are left in for demo purposes.