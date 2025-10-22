# Welcome to the Forecast-Accuracy-Analysis Wiki
[Code](https://github.com/jonnylgreenwood/Forecast-Accuracy-Analysis)

[Power BI](https://app.powerbi.com/view?r=eyJrIjoiOGNiYzk1MDItMWUwMS00MDhkLWIzOWItNzE0ZDNmNjkzZDZkIiwidCI6IjczYTViZmNkLTE5OGMtNGE3MS05NjhiLWJiYTY5NGI1ZGM5ZSJ9)

This project is a personal initiative designed to demonstrate my end-to-end capabilities across **data analytics, engineering, and visualization**. It showcases not only technical execution, but also documentation, project management, and professional standards.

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

# Power BI Reporting
## [Interactive Dashboard on Power BI Service](https://app.powerbi.com/view?r=eyJrIjoiOGNiYzk1MDItMWUwMS00MDhkLWIzOWItNzE0ZDNmNjkzZDZkIiwidCI6IjczYTViZmNkLTE5OGMtNGE3MS05NjhiLWJiYTY5NGI1ZGM5ZSJ9)