This page outlines the full process used to build and maintain the **Business Insights** analytics pipeline

### 🏗️ [01_Setup_Database](https://github.com/jonnylgreenwood/Business-Insights/tree/main/SQL/01_Setup_Database)

Create base databases (L0 → L2). L0 is populated with raw data exactly as received.

| File                                        | Description                                                  | Run Command                                        |
| ------------------------------------------- | ------------------------------------------------------------ | -------------------------------------------------- |
| `SQL/01_Setup_Database/001_create_L0_db.py` | Creates the L0 (raw) database and imports all source files.  | `python SQL/01_Setup_Database/001_create_L0_db.py` |
| `SQL/01_Setup_Database/002_create_L1_db.py` | Creates the L1 database for standardised data.               | `python SQL/01_Setup_Database/002_create_L1_db.py` |
| `SQL/01_Setup_Database/003_create_L2_db.py` | Creates the L2 database for curated and analysis-ready data. | `python SQL/01_Setup_Database/003_create_L2_db.py` |

### 🧹 [02_L1](https://github.com/jonnylgreenwood/Business-Insights/tree/main/SQL/02_L1)

Pull data from L0 to L1.
Focus on cleaning, normalising, and modelling data for consistency and relational structure.

| File                                     | Description                                                      | Run Command                                        |
| ---------------------------------------- | ---------------------------------------------------------------- | -------------------------------------------------- |
| `SQL/02_L1/01_L1_from_L0_ingest_std.sql` | Ingests raw L0 data into L1 and applies initial standardisation. | `duckdb -f SQL/02_L1/01_L1_from_L0_ingest_std.sql` |
| `SQL/02_L1/02_L1_keys.sql`               | Generates surrogate keys and relationships.                      | `duckdb -f SQL/02_L1/02_L1_keys.sql`               |
| `SQL/02_L1/03_L1_remove_keyed_cols.sql`  | Removes redundant columns post-relationship creation.            | `duckdb -f SQL/02_L1/03_L1_remove_keyed_cols.sql`  |

### 🧮 [04_L2](https://github.com/jonnylgreenwood/Business-Insights/tree/main/SQL/04_L2)

Pulls data from L1 to L2, adding business logic and analytical enrichments such as forecasting scaffolds and date periods.


| File                                             | Description                                      | Run Command                                                |
| ------------------------------------------------ | ------------------------------------------------ | ---------------------------------------------------------- |
| `SQL/04_L2/01_L2_from_L1_ingest.sql`             | Ingests standardised data from L1.               | `duckdb -f SQL/04_L2/01_L2_from_L1_ingest.sql`             |
| `SQL/04_L2/02_create_L2_sales_long.sql`          | Creates long-format sales table for analysis.    | `duckdb -f SQL/04_L2/02_create_L2_sales_long.sql`          |
| `SQL/04_L2/03_create_forecast_calendar.sql`      | Generates a dynamic forecast calendar.           | `duckdb -f SQL/04_L2/03_create_forecast_calendar.sql`      |
| `SQL/04_L2/04_create_L2_sales_long_extended.sql` | Adds derived fields and metrics.                 | `duckdb -f SQL/04_L2/04_create_L2_sales_long_extended.sql` |
| `SQL/04_L2/05_generate_date_periods.sql`         | Creates rolling date windows for trend analysis. | `duckdb -f SQL/04_L2/05_generate_date_periods.sql`         |
| `SQL/04_L2/06_generate_calendar_events.sql`      | Adds contextual events for correlation testing.  | `duckdb -f SQL/04_L2/06_generate_calendar_events.sql`      |

### 🔮 [05_Enrichment](https://github.com/jonnylgreenwood/Business-Insights/tree/main/SQL/05_Enrichment)

Additional processing for forecasts, profiling, and KPI computation.

Forecasts
| File                                              | Description                                                           | Run Command                                              |
| ------------------------------------------------- | --------------------------------------------------------------------- | -------------------------------------------------------- |
| `SQL/05_Enrichment/Forecasts/01_get_forecasts.py` | Generates forecast data and appends results to the L2 extended table. | `python SQL/05_Enrichment/Forecasts/01_get_forecasts.py` |

Profiling
| File                                                  | Description                                                                       | Run Command                                                  |
| ----------------------------------------------------- | --------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| `SQL/05_Enrichment/Profiling/01_database_profiles.py` | Creates database profiling summaries, published to the GitHub wiki for reference. | `python SQL/05_Enrichment/Profiling/01_database_profiles.py` |

KPIs
| File                                                  | Description                                    | Run Command                                                     |
| ----------------------------------------------------- | ---------------------------------------------- | --------------------------------------------------------------- |
| `SQL/05_Enrichment/KPIs/kpi_cat_summary.sql`          | Category-level summary statistics.             | `duckdb -f SQL/05_Enrichment/KPIs/kpi_cat_summary.sql`          |
| `SQL/05_Enrichment/KPIs/kpi_event_correlations.sql`   | Correlation between calendar events and sales. | `duckdb -f SQL/05_Enrichment/KPIs/kpi_event_correlations.sql`   |
| `SQL/05_Enrichment/KPIs/kpi_month_var.sql`            | Month-over-month variance metrics.             | `duckdb -f SQL/05_Enrichment/KPIs/kpi_month_var.sql`            |
| `SQL/05_Enrichment/KPIs/kpi_product_coeff.sql`        | Coefficients of variation by product.          | `duckdb -f SQL/05_Enrichment/KPIs/kpi_product_coeff.sql`        |
| `SQL/05_Enrichment/KPIs/kpi_seasonality_strength.sql` | Seasonal strength indicators.                  | `duckdb -f SQL/05_Enrichment/KPIs/kpi_seasonality_strength.sql` |
| `SQL/05_Enrichment/KPIs/kpi_store_coverage.sql`       | Coverage and completeness by store.            | `duckdb -f SQL/05_Enrichment/KPIs/kpi_store_coverage.sql`       |


## 📦 [06_L2_to_pbi](https://github.com/jonnylgreenwood/Business-Insights/tree/main/SQL/06_L2_to_pbi)

Prepare and export datasets for Power BI consumption.
Tables are written as Parquet files and split automatically to handle Power BI memory constraints.

| File                                       | Description                                  | Run Command                                       |
| ------------------------------------------ | -------------------------------------------- | ------------------------------------------------- |
| `SQL/06_L2_to_pbi/032_Prep_for_pbi.sql`    | Cleans and flattens curated data for export. | `duckdb -f SQL/06_L2_to_pbi/032_Prep_for_pbi.sql` |
| `SQL/06_L2_to_pbi/033_split_parquet.py`    | Splits Parquet files into manageable chunks. | `python SQL/06_L2_to_pbi/033_split_parquet.py`    |
| `SQL/06_L2_to_pbi/034_profile_parquets.py` | Profiles and validates Parquet outputs.      | `python SQL/06_L2_to_pbi/034_profile_parquets.py` |

### ✅ [98_dq_checks](https://github.com/jonnylgreenwood/Business-Insights/tree/main/SQL/98_dq_checks)

Validation layer ensuring no data integrity issues are introduced throughout the process.

| File                                      | Description                                                     | Run Command                                      |
| ----------------------------------------- | --------------------------------------------------------------- | ------------------------------------------------ |
| `SQL/98_dq_checks/001_raw_data_truths.py` | Validates original L0 data matches expected formats and counts. | `python SQL/98_dq_checks/001_raw_data_truths.py` |
| `SQL/98_dq_checks/002_sql_data_truths.py` | Cross-checks key logic across L1–L2 transformations.            | `python SQL/98_dq_checks/002_sql_data_truths.py` |
| `SQL/98_dq_checks/003_dq_test.py`         | Runs automated quality checks on all layers.                    | `python SQL/98_dq_checks/003_dq_test.py`         |