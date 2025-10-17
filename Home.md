Welcome to the Forecast-Accuracy-Analysis wiki!

Database and table profiles are documented below. These pages are auto generated using python scripts

# [L0_forecast_accuracy](L0_forecast_accuracy)
## 🧩 Layer 0 (L0) — Raw Data Layer

Purpose: Hold untransformed source data exactly as received.
* Directly loaded from CSVs or external extracts (e.g., sales, prices, calendar).
* No structural or naming changes — preserves original column names like d_1 ... d_1941.
* Serves as a reproducible “source of truth” for reprocessing or validation.
* Tables typically mirror upstream datasets (e.g. sales_train_validation, calendar, sell_prices).

# [L1_forecast_accuracy](L1_forecast_accuracy)
## 🧱 Layer 1 (L1) — Modeling & Integration Layer

Purpose: Standardize and reshape raw data for consistency and relational modeling.
* Unpivots wide sales data (e.g., daily d_ columns → date/sales format).
* Creates dimension tables (dim_store, dim_product, dim_calendar, dim_sell_prices).
* Introduces keys and joins across datasets (store_id, product_id, date).
* Handles data type alignment, missing-value handling, and normalization.

# [L2_forecast_accuracy](L2_forecast_accuracy)
## 📊 Layer 2 (L2) — Analytics & Presentation Layer

Purpose: Deliver curated, analysis-ready data for reporting and forecasting.
* Builds fact tables for Power BI or analytical models (e.g. fact_sales_enriched).
* Incorporates derived metrics (MAPE, bias, forecast error).
* Links all dimensions via surrogate keys.
* Exports to lightweight Parquet files for Power BI ingestion.