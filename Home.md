# Welcome to the Forecast-Accuracy-Analysis wiki!

This is a personal project I took on to showcase my capabilities across a range of skills and software.

Before starting, I set out to create the following
* a data pipeline, ranging from the initial ingestion of data, 


**Please use the navigation on the right to explore further pages**

[Code](https://github.com/jonnylgreenwood/Forecast-Accuracy-Analysis)

Data source: [Walmart retail, M5 Forecasting - Accuracy](https://www.kaggle.com/competitions/m5-forecasting-accuracy/data)

# Power BI Reporting
## [Interactive Dashboard on Power BI Service](https://app.powerbi.com/view?r=eyJrIjoiOGNiYzk1MDItMWUwMS00MDhkLWIzOWItNzE0ZDNmNjkzZDZkIiwidCI6IjczYTViZmNkLTE5OGMtNGE3MS05NjhiLWJiYTY5NGI1ZGM5ZSJ9)

## [PDF Version](https://github.com/jonnylgreenwood/Forecast-Accuracy-Analysis/blob/main/Power%20Bi/m5_forecasting_accuracy%20(1).pdf)

[![Walmart Dashboard PDF Preview](https://raw.githubusercontent.com/jonnylgreenwood/Forecast-Accuracy-Analysis/refs/heads/main/Power%20Bi/m5_forecasting_accuracy.png)](https://github.com/jonnylgreenwood/Forecast-Accuracy-Analysis/blob/main/Power%20Bi/m5_forecasting_accuracy%20(1).pdf)

# SQL

Process, database and table profiles are documented below.

# [L0_forecast_accuracy](L0_forecast_accuracy)
## 🧩 Layer 0 (L0) Database — Raw Data Layer

Purpose: Hold untransformed source data exactly as received.
* Directly loaded from CSVs or external extracts (e.g., sales, prices, calendar).
* No structural or naming changes — preserves original column names like d_1 ... d_1941.
* Serves as a reproducible “source of truth” for reprocessing or validation.
* Tables typically mirror upstream datasets (e.g. sales_train_validation, calendar, sell_prices).

# [L1_forecast_accuracy](L1_forecast_accuracy)
## 🧱 Layer 1 (L1) Database — Modeling & Integration Layer

Purpose: Standardize and reshape raw data for consistency and relational modeling.
* Unpivots wide sales data (e.g., daily d_ columns → date/sales format).
* Creates dimension tables (dim_store, dim_product, dim_calendar, dim_sell_prices).
* Introduces keys and joins across datasets (store_id, product_id, date).
* Handles data type alignment, missing-value handling, and normalization.

# [L2_forecast_accuracy](L2_forecast_accuracy)
## 📊 Layer 2 (L2) Database — Analytics & Presentation Layer

Purpose: Deliver curated, analysis-ready data for reporting and forecasting.
* Builds fact tables for Power BI or analytical models (e.g. fact_sales_enriched).
* Incorporates derived metrics (MAPE, bias, forecast error).
* Links all dimensions via surrogate keys.
* Exports to lightweight Parquet files for Power BI ingestion.

## [forecast-accuracy-analysis/SQL/](https://github.com/jonnylgreenwood/Forecast-Accuracy-Analysis/tree/main/SQL)
### [01_Setup_Database](https://github.com/jonnylgreenwood/Forecast-Accuracy-Analysis/tree/main/SQL/01_Setup_Database)
| File | Description |
| --- | --- |
|001 create_L0_db.py|Create L0 database|
|002 create_L1_db.py|Create L1 database|
|003 create_L2_db.py|Create L2 database|
|010_csv_to_L0.sql|Reads csv files, used in 001 to populate database|

### [02_L1](https://github.com/jonnylgreenwood/Forecast-Accuracy-Analysis/tree/main/SQL/02_L1)
| File | Description |
| --- | --- |
|012_L1_hierarchies.sql|Copies from L0 to L1. Uses L1 and attaches L0|
|015_L1_sales_columns_helper.sql|Helper file - is used to generate a list of date column headers from L0.sales_train_evaluation. Cannot be dynamic due to duckdb limitations|
|016_L1_keys.sql|L1 tables are loaded and ROW_NUMBER() is used to create keys. These keys are then propagated as foreign keys to other tables|
|017_L1_remove_after_keys.sql|Removes non-key columns with a key pair|

<!-- ### [03_Profile Data](https://github.com/jonnylgreenwood/Forecast-Accuracy-Analysis/tree/main/SQL/03_Profile%20Data)
| File | Description |
| --- | --- |
|020_profile_sales.sql||
|021_profile_dims.sql||
|022_profile_meta.sql|| -->

### [04_L2](https://github.com/jonnylgreenwood/Forecast-Accuracy-Analysis/tree/main/SQL/04_L2)
| File | Description |
| --- | --- |
|00_Create_events.sql||
|00_create_snap.sql||
|030_L2_copy_from_L1.sql|Copies from L1 to L2. Uses L2 and attaches L1|
|032_Prep_for_pbi.sql|Create .parquet files for powerbi load using L2 data|
|034_profile_parquets.py|Returns table_name, dtype, row count, unique value count and null count for all .parquet files in SQL/outputs/parquet|
|035_parquets_to_csv.py|Converts .parquet to .csv|
|041_L2_sales_long.sql|Unpivots dates in L2_sales and creates L2_sales_long table - Key table for analytics|


### [05_Enrichment](https://github.com/jonnylgreenwood/Forecast-Accuracy-Analysis/tree/main/SQL/05_Enrichment)
| File | Description |
| --- | --- |
|db_check.sql|SELECT current_database(); - used to confirm database being written to|
|kpi_cat_summary.sql|Sumrizes data points by category|
|kpi_event_correlations.sql|Assess sales uplift or downlift based on calendar events (eg black fiday)|
|kpi_month_var.sql||
|kpi_product_coeff.sql|[Statistical test: avg_sales, std_sales, coeff_var, coeff_one_or_higher, has_missing_sales, has_negative_sales](https://github.com/jonnylgreenwood/Forecast-Accuracy-Analysis/wiki/Data-Investigation#at-product_key-level)|
|kpi_seasonality_strength.sql||
|kpi_store_coverage.sql|Returns product key and categories them into 5 ranges from least seasonality to most seasonality|
|l2_calendar_events.sql|Creates a calendar events table (eg black friday)|
|l2_macros_event_window_lift.sql|Used in event correlations to window event dates|
|l2_macros.sql|Adds macro sales_join() to current database. sales_join() rebuilds the sales_long table with all calendar, store and product dimensions - used in most KPIs|

### [99_Utility](https://github.com/jonnylgreenwood/Forecast-Accuracy-Analysis/tree/main/SQL/99_Utility)
| File | Description |
| --- | --- |
|900_convert_csvs_to_markdown.py|Converts csv to markdown|
|901_export_tables_to_md.py|Converts table to markdown|
|904_database_profiles.py|Used to generate markdown file per table, incl 'Column, SQL Type, Length, Count, Nulls, Unique, Min, Max, Sample'|

