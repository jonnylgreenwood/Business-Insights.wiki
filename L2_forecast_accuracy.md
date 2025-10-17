# 🗄️ L2_forecast_accuracy

This page contains table summaries and column profiles.

## 📊 Database Tables

| Table | Row Count |
|--------|------------|
| `calendar_events` | 1,969 |
| `data_quality_kpis` | 1 |
| `dim_calendar` | 1,969 |
| `dim_product` | 3,049 |
| `dim_sell_prices` | 6,841,121 |
| `dim_store` | 10 |
| `event_windows_pearson_correlations` | 1 |
| `event_window_lifts` | 78 |
| `l2_sales` | 30,490 |
| `l2_sales_long` | 18,939,271 |
| `sales_profile` | 3,049 |

---
## `calendar_events`

**Row count:** 1,969

| Column | SQL Type | Length | Count | Nulls | Unique | Min | Max | Sample |
|---------|-----------|---------|--------|--------|---------|-----|-----|---------|
| `date_key` | BIGINT | 8 | 1,969 | 0 | 1,969 | 1.0 | 1969.0 | [1, 2, 3] |
| `date` | UNKNOWN |  | 1,969 | 0 | 1,969 | nan | nan | [Timestamp('2011-01-29 00:00:00'), Timestamp('2011-01-30 00:00:00'), Timestamp('2011-01-31 00:00:00')] |
| `month` | BIGINT | 8 | 1,969 | 0 | 12 | 1.0 | 12.0 | [1, 2, 3] |
| `weekday_index` | BIGINT | 8 | 1,969 | 0 | 7 | 1.0 | 7.0 | [1, 2, 3] |
| `is_superbowl` | INTEGER | 4 | 1,969 | 0 | 2 | 0.0 | 1.0 | [0, 1] |
| `is_valentines` | INTEGER | 4 | 1,969 | 0 | 2 | 0.0 | 1.0 | [0, 1] |
| `is_presidents_day` | INTEGER | 4 | 1,969 | 0 | 2 | 0.0 | 1.0 | [0, 1] |
| `is_easter` | INTEGER | 4 | 1,969 | 0 | 2 | 0.0 | 1.0 | [0, 1] |
| `is_cinco_de_mayo` | INTEGER | 4 | 1,969 | 0 | 2 | 0.0 | 1.0 | [0, 1] |
| `is_orthodox_easter` | INTEGER | 4 | 1,969 | 0 | 2 | 0.0 | 1.0 | [0, 1] |
| `is_independence_day` | INTEGER | 4 | 1,969 | 0 | 2 | 0.0 | 1.0 | [0, 1] |
| `is_new_year` | INTEGER | 4 | 1,969 | 0 | 2 | 0.0 | 1.0 | [0, 1] |
| `is_christmas` | INTEGER | 4 | 1,969 | 0 | 2 | 0.0 | 1.0 | [0, 1] |
| `is_black_friday` | INTEGER | 4 | 1,969 | 0 | 2 | 0.0 | 1.0 | [0, 1] |
| `is_month_end` | INTEGER | 4 | 1,969 | 0 | 2 | 0.0 | 1.0 | [1, 0] |
| `is_month_start` | INTEGER | 4 | 1,969 | 0 | 2 | 0.0 | 1.0 | [0, 1] |
| `is_weekend` | INTEGER | 4 | 1,969 | 0 | 2 | 0.0 | 1.0 | [1, 0] |

---
## `data_quality_kpis`

**Row count:** 1

| Column | SQL Type | Length | Count | Nulls | Unique | Min | Max | Sample |
|---------|-----------|---------|--------|--------|---------|-----|-----|---------|
| `total_products` | BIGINT | 8 | 1 | 0 | 1 | 3049.0 | 3049.0 | [3049] |
| `tot_coeff_one_or_higher` | DOUBLE | 8 | 1 | 0 | 1 | 164.0 | 164.0 | [164.0] |
| `tot_missing_sales` | DOUBLE | 8 | 1 | 0 | 1 | 0.0 | 0.0 | [0.0] |
| `tot_negative_sales` | DOUBLE | 8 | 1 | 0 | 1 | 0.0 | 0.0 | [0.0] |
| `pct_high_variability` | DOUBLE | 8 | 1 | 0 | 1 | 5.38 | 5.38 | [5.38] |

---
## `dim_calendar`

**Row count:** 1,969

| Column | SQL Type | Length | Count | Nulls | Unique | Min | Max | Sample |
|---------|-----------|---------|--------|--------|---------|-----|-----|---------|
| `date_key` | BIGINT | 8 | 1,969 | 0 | 1,969 | 1.0 | 1969.0 | [1, 2, 3] |
| `date` | UNKNOWN |  | 1,969 | 0 | 1,969 | nan | nan | [Timestamp('2011-01-29 00:00:00'), Timestamp('2011-01-30 00:00:00'), Timestamp('2011-01-31 00:00:00')] |
| `wm_yr_wk` | BIGINT | 8 | 1,969 | 0 | 282 | 11101.0 | 11621.0 | [11101, 11102, 11103] |
| `weekday` | VARCHAR | 255 | 1,969 | 0 | 7 | nan | nan | ['Saturday', 'Sunday', 'Monday'] |
| `wday` | BIGINT | 8 | 1,969 | 0 | 7 | 1.0 | 7.0 | [1, 2, 3] |
| `month` | BIGINT | 8 | 1,969 | 0 | 12 | 1.0 | 12.0 | [1, 2, 3] |
| `year` | BIGINT | 8 | 1,969 | 0 | 6 | 2011.0 | 2016.0 | [2011, 2012, 2013] |
| `d` | VARCHAR | 255 | 1,969 | 0 | 1,969 | nan | nan | ['d_1', 'd_2', 'd_3'] |
| `event_name_1` | VARCHAR | 255 | 1,969 | 1,807 | 30 | nan | nan | ['SuperBowl', 'ValentinesDay', 'PresidentsDay'] |
| `event_type_1` | VARCHAR | 255 | 1,969 | 1,807 | 4 | nan | nan | ['Sporting', 'Cultural', 'National'] |
| `event_name_2` | VARCHAR | 255 | 1,969 | 1,964 | 4 | nan | nan | ['Easter', 'Cinco De Mayo', 'OrthodoxEaster'] |
| `event_type_2` | VARCHAR | 255 | 1,969 | 1,964 | 2 | nan | nan | ['Cultural', 'Religious'] |
| `snap_CA` | BIGINT | 8 | 1,969 | 0 | 2 | 0.0 | 1.0 | [0, 1] |
| `snap_TX` | BIGINT | 8 | 1,969 | 0 | 2 | 0.0 | 1.0 | [0, 1] |
| `snap_WI` | BIGINT | 8 | 1,969 | 0 | 2 | 0.0 | 1.0 | [0, 1] |

---
## `dim_product`

**Row count:** 3,049

| Column | SQL Type | Length | Count | Nulls | Unique | Min | Max | Sample |
|---------|-----------|---------|--------|--------|---------|-----|-----|---------|
| `product_key` | BIGINT | 8 | 3,049 | 0 | 3,049 | 1.0 | 3049.0 | [1, 2, 3] |
| `cat_id` | VARCHAR | 255 | 3,049 | 0 | 3 | nan | nan | ['HOBBIES', 'HOUSEHOLD', 'FOODS'] |
| `dept_id` | VARCHAR | 255 | 3,049 | 0 | 7 | nan | nan | ['HOBBIES_1', 'HOBBIES_2', 'HOUSEHOLD_1'] |
| `item_id` | VARCHAR | 255 | 3,049 | 0 | 3,049 | nan | nan | ['HOBBIES_1_013', 'HOBBIES_1_014', 'HOBBIES_1_020'] |

---
## `dim_sell_prices`

**Row count:** 6,841,121

| Column | SQL Type | Length | Count | Nulls | Unique | Min | Max | Sample |
|---------|-----------|---------|--------|--------|---------|-----|-----|---------|
| `sell_price_key` | BIGINT | 8 | 6,841,121 | 0 | 6,841,121 | 1.0 | 6841121.0 | [1, 2, 3] |
| `store_key` | BIGINT | 8 | 6,841,121 | 0 | 10 | 1.0 | 10.0 | [3, 4, 9] |
| `product_key` | BIGINT | 8 | 6,841,121 | 0 | 3,049 | 1.0 | 3049.0 | [125, 2354, 1251] |
| `wm_yr_wk` | BIGINT | 8 | 6,841,121 | 0 | 282 | 11101.0 | 11621.0 | [11302, 11225, 11330] |
| `sell_price` | DOUBLE | 8 | 6,841,121 | 0 | 1,048 | 0.01 | 107.32 | [2.24, 8.88, 2.88] |

---
## `dim_store`

**Row count:** 10

| Column | SQL Type | Length | Count | Nulls | Unique | Min | Max | Sample |
|---------|-----------|---------|--------|--------|---------|-----|-----|---------|
| `store_key` | BIGINT | 8 | 10 | 0 | 10 | 1.0 | 10.0 | [1, 2, 3] |
| `store_id` | VARCHAR | 255 | 10 | 0 | 10 | nan | nan | ['CA_3', 'TX_2', 'CA_1'] |
| `state_id` | VARCHAR | 255 | 10 | 0 | 3 | nan | nan | ['CA', 'TX', 'WI'] |

---
## `event_windows_pearson_correlations`

**Row count:** 1

| Column | SQL Type | Length | Count | Nulls | Unique | Min | Max | Sample |
|---------|-----------|---------|--------|--------|---------|-----|-----|---------|
| `r_weekend` | DOUBLE | 8 | 1 | 0 | 1 | 0.04791196602487394 | 0.04791196602487394 | [0.04791196602487394] |
| `r_month_end` | DOUBLE | 8 | 1 | 0 | 1 | -0.013670265593969638 | -0.013670265593969638 | [-0.013670265593969638] |
| `r_month_start` | DOUBLE | 8 | 1 | 0 | 1 | 0.008493970059913713 | 0.008493970059913713 | [0.008493970059913713] |

---
## `event_window_lifts`

**Row count:** 78

| Column | SQL Type | Length | Count | Nulls | Unique | Min | Max | Sample |
|---------|-----------|---------|--------|--------|---------|-----|-----|---------|
| `holiday` | VARCHAR | 255 | 78 | 0 | 13 | nan | nan | ['month_end', 'month_start', 'weekend'] |
| `event_window` | VARCHAR | 255 | 78 | 0 | 6 | nan | nan | ['7_days_before', '3_days_before', '3_days_before_and_after'] |
| `avg_sales` | DOUBLE | 8 | 78 | 5 | 73 | 8.888468635123909 | 11.504674347057827 | [9.739772952875486, 9.655644739671375, 9.793919707455917] |
| `pct_lift` | DOUBLE | 8 | 78 | 5 | 59 | -12.15 | 15.96 | [-4.59, -5.41, -4.06] |

---
## `l2_sales`

**Row count:** 30,490

| Column | SQL Type | Length | Count | Nulls | Unique | Min | Max | Sample |
|---------|-----------|---------|--------|--------|---------|-----|-----|---------|
| `d_1 → d_1941` | BIGINT | 8 | varies | varies | ~ | 0 | max per day | 1941 sequential daily columns |
| `sales_key` | BIGINT | 8 | 30,490 | 0 | 30,490 | 1 | 30490 | [1, 2, 3] |
| `store_key` | BIGINT | 8 | 30,490 | 0 | 10 | 1 | 10 | [3, 6, 1] |
| `product_key` | BIGINT | 8 | 30,490 | 0 | 3,049 | 1 | 3049 | [2037, 381, 945] |

---
## `l2_sales_long`

**Row count:** 18,939,271

| Column | SQL Type | Length | Count | Nulls | Unique | Min | Max | Sample |
|---------|-----------|---------|--------|--------|---------|-----|-----|---------|
| `product_key` | BIGINT | 8 | 18,939,271 | 0 | 3,049 | 1.0 | 3049.0 | [2349, 1588, 1781] |
| `store_key` | BIGINT | 8 | 18,939,271 | 0 | 10 | 1.0 | 10.0 | [6, 1, 9] |
| `date_key` | BIGINT | 8 | 18,939,271 | 0 | 1,941 | 1.0 | 1941.0 | [1565, 175, 483] |
| `sell_price_key` | BIGINT | 8 | 18,939,271 | 0 | 5,110,257 | 1.0 | 6841121.0 | [1105921, 1105923, 1105924] |
| `sales` | BIGINT | 8 | 18,939,271 | 0 | 418 | 1.0 | 763.0 | [1, 3, 4] |
| `sales_value` | DOUBLE | 8 | 18,939,271 | 0 | 10,392 | 0.01 | 2164.3199999999997 | [14.47, 6.97, 1.94] |

---
## `sales_profile`

**Row count:** 3,049

| Column | SQL Type | Length | Count | Nulls | Unique | Min | Max | Sample |
|---------|-----------|---------|--------|--------|---------|-----|-----|---------|
| `product_key` | BIGINT | 8 | 3,049 | 0 | 3,049 | 1 | 3049 | [1, 2, 3] |
| `obs` | BIGINT | 8 | 3,049 | 0 | 2,711 | 509 | 19322 | [3613, 11192, 3679] |
| `avg_sales` | DOUBLE | 8 | 3,049 | 0 | 3,049 | 0.5577710109622411 | 161.914291562429 | [2.4601826736784025, 3.45133845604005, 14.902805110084252] |
| `std_sales` | DOUBLE | 8 | 3,049 | 0 | 3,049 | 0.24707429287744254 | 179.19680230189266 | [1.056584599367266, 3.129548788719051, 6.431394041370409] |
| `coeff_var` | DOUBLE | 8 | 3,049 | 0 | 3,049 | 0.1909683029236924 | 3.8571649047774117 | [0.4294740429935179, 0.9067638044139521, 0.4315559382185365] |
| `coeff_one_or_higher` | BOOLEAN | 1 | 3,049 | 0 | 2 | False | True | [False, True] |
| `has_missing_sales` | BOOLEAN | 1 | 3,049 | 0 | 1 | False | False | [False] |
| `has_negative_sales` | BOOLEAN | 1 | 3,049 | 0 | 1 | False | False | [False] |

---
