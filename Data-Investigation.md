
# SQL KPIs

`Sample data` [calendar_events.md](https://github.com/jonnylgreenwood/Forecast-Accuracy-Analysis/blob/main/exports/calendar_events.md)

`SQL script` [Forecast-Accuracy-Analysis/SQL/05_Enrichment/kpi_event_correlations.sql](https://github.com/jonnylgreenwood/Forecast-Accuracy-Analysis/blob/main/SQL/05_Enrichment/kpi_event_correlations.sql)

## Pearson correlation
`SQL script` [kpi_event_correlations.sql](https://github.com/jonnylgreenwood/Forecast-Accuracy-Analysis/blob/main/SQL/05_Enrichment/kpi_event_correlations.sql)
|    |   r_weekend |   r_month_end |   r_month_start |
|----|-------------|---------------|-----------------|
|  0 |    0.047912 |    -0.0136703 |      0.00849397 |
* Weekend - Slight positive relationship — sales are very slightly higher on weekends
* Month End - Essentially no relationship — a tiny negative tilt, maybe mildly lower sales right before close
* Month Start - Almost flat — no real linear link between start of month and sales

## Sales Profile
### At product_key level
`kpi_product_coeff.sql` (https://github.com/jonnylgreenwood/Forecast-Accuracy-Analysis/blob/main/SQL/05_Enrichment/kpi_product_coeff.sql)

`sales_profile.md` (https://github.com/jonnylgreenwood/Forecast-Accuracy-Analysis/blob/main/exports/sales_profile.md)
|    |   product_key |   obs |   avg_sales |   std_sales |   coeff_var | coeff_one_or_higher   | has_missing_sales   | has_negative_sales   |
|----|---------------|-------|-------------|-------------|-------------|-----------------------|---------------------|----------------------|
|  0 |             1 |  3613 |     2.46018 |    1.05658  |    0.429474 | False                 | False               | False                |
|  1 |             2 | 11192 |     3.45134 |    3.12955  |    0.906764 | False                 | False               | False                |
|  2 |             3 |  3679 |    14.9028  |    6.43139  |    0.431556 | False                 | False               | False                |
|  3 |             4 |  6313 |     9.96567 |    4.57099  |    0.458673 | False                 | False               | False                |
|  4 |             5 | 10017 |     3.6638  |    3.36254  |    0.917774 | False                 | False               | False                |
|  5 |             6 |  3914 |    10.9149  |    5.46539  |    0.500729 | False                 | False               | False                |
|  6 |             7 |   818 |     1.39334 |    0.696043 |    0.499551 | False                 | False               | False                |
|  7 |             8 |  6802 |     3.11487 |    1.88288  |    0.604482 | False                 | False               | False                |
|  8 |             9 |  5200 |     9.44374 |    4.68907  |    0.496527 | False                 | False               | False                |
|  9 |            10 |  1857 |    19.7659  |    7.56403  |    0.382681 | False                 | False               | False                |

### Summary
`SQL script` https://github.com/jonnylgreenwood/Forecast-Accuracy-Analysis/blob/main/SQL/05_Enrichment/kpi_product_coeff.sql

`Sample data` [data_quality_kpis.md](https://github.com/jonnylgreenwood/Forecast-Accuracy-Analysis/blob/main/exports/data_quality_kpis.md)
|    |   total_products |   tot_coeff_one_or_higher |   tot_missing_sales |   tot_negative_sales |   pct_high_variability |
|----|------------------|---------------------------|---------------------|----------------------|------------------------|
|  0 |             3049 |                       164 |                   0 |                    0 |                   5.38 |

* total_products - 3,049 products in the dataset
* tot_coeff_one_or_higher - 164 products have a coefficient of variation (CV) ≥ 1, meaning their sales are highly volatile relative to their mean.
* tot_missing_sales - No missing sales records
* tot_negative_sales - No negatives, suggests sales are already cleaned.
* pct_high_variability - 5.38 %, about 1 in 20 products show extremely volatile sales patterns. These are flagged.
