# 🗄️ L2_forecast_accuracy

This page contains table summaries and column profiles.

## 📊 Database Tables

| Table | Row Count |
|--------|------------|
| `calendar_events` | 1,969 |
| `data_quality_kpis` | 1 |
| `dim_calendar` | 2,334 |
| `dim_calendar_forecast` | 2,149 |
| `dim_product` | 3,049 |
| `dim_sell_prices` | 6,841,121 |
| `dim_store` | 10 |
| `dq_results` | 58,574 |
| `dq_truths` | 23,417 |
| `dq_truths_sql` | 47,304 |
| `event_windows_pearson_correlations` | 1 |
| `event_window_lifts` | 78 |
| `l2_sales` | 30,490 |
| `l2_sales_long` | 18,939,271 |
| `l2_sales_long_extended` | 71,163,660 |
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

**Row count:** 2,334

| Column | SQL Type | Length | Count | Nulls | Unique | Min | Max | Sample |
|---------|-----------|---------|--------|--------|---------|-----|-----|---------|
| `date_key` | BIGINT | 8 | 2,334 | 0 | 2,334 | 1 | 2334 | [1, 2, 3] |
| `date` | UNKNOWN |  | 2,334 | 0 | 2,334 | None | None | [Timestamp('2011-01-29 00:00:00'), Timestamp('2011-01-30 00:00:00'), Timestamp('2011-01-31 00:00:00')] |
| `wm_yr_wk` | BIGINT | 8 | 2,334 | 0 | 647 | 11101 | 11986 | [11101, 11102, 11103] |
| `weekday` | VARCHAR | 255 | 2,334 | 0 | 7 | None | None | ['Saturday', 'Sunday', 'Monday'] |
| `wday` | BIGINT | 8 | 2,334 | 0 | 8 | 0 | 7 | [1, 2, 3] |
| `month` | BIGINT | 8 | 2,334 | 0 | 12 | 1 | 12 | [1, 2, 3] |
| `year` | BIGINT | 8 | 2,334 | 0 | 7 | 2011 | 2017 | [2011, 2012, 2013] |
| `d` | VARCHAR | 255 | 2,334 | 0 | 2,334 | None | None | ['d_1', 'd_2', 'd_3'] |
| `event_name_1` | VARCHAR | 255 | 2,334 | 2,172 | 30 | None | None | ['SuperBowl', 'ValentinesDay', 'PresidentsDay'] |
| `event_type_1` | VARCHAR | 255 | 2,334 | 2,172 | 4 | None | None | ['Sporting', 'Cultural', 'National'] |
| `event_name_2` | VARCHAR | 255 | 2,334 | 2,329 | 4 | None | None | ['Easter', 'Cinco De Mayo', 'OrthodoxEaster'] |
| `event_type_2` | VARCHAR | 255 | 2,334 | 2,329 | 2 | None | None | ['Cultural', 'Religious'] |
| `snap_CA` | UNKNOWN |  | 2,334 | 365 | 2 | 0 | 1 | [0, 1] |
| `snap_TX` | UNKNOWN |  | 2,334 | 365 | 2 | 0 | 1 | [0, 1] |
| `snap_WI` | UNKNOWN |  | 2,334 | 365 | 2 | 0 | 1 | [0, 1] |
| `isfuture` | BOOLEAN | 1 | 2,334 | 0 | 2 | False | True | [False, True] |

---
## `dim_calendar_forecast`

**Row count:** 2,149

| Column | SQL Type | Length | Count | Nulls | Unique | Min | Max | Sample |
|---------|-----------|---------|--------|--------|---------|-----|-----|---------|
| `date_key` | INTEGER | 4 | 2,149 | 0 | 2,149 | 20110129 | 20161216 | [20110129, 20110130, 20110131] |
| `date` | UNKNOWN |  | 2,149 | 0 | 2,149 | None | None | [Timestamp('2011-01-29 00:00:00'), Timestamp('2011-01-30 00:00:00'), Timestamp('2011-01-31 00:00:00')] |
| `year` | BIGINT | 8 | 2,149 | 0 | 6 | 2011 | 2016 | [2011, 2012, 2013] |
| `month` | BIGINT | 8 | 2,149 | 0 | 12 | 1 | 12 | [1, 2, 3] |
| `day` | BIGINT | 8 | 2,149 | 0 | 31 | 1 | 31 | [29, 30, 31] |
| `year_month` | VARCHAR | 255 | 2,149 | 0 | 72 | None | None | ['2011-01', '2011-02', '2011-03'] |
| `weekday` | BIGINT | 8 | 2,149 | 0 | 7 | 0 | 6 | [6, 0, 1] |
| `period_type` | VARCHAR | 255 | 2,149 | 0 | 4 | None | None | ['HISTORICAL', 'SHORT_TERM_FORECAST', 'MID_TERM_FORECAST'] |
| `is_future` | BOOLEAN | 1 | 2,149 | 0 | 2 | False | True | [False, True] |

---
## `dim_product`

**Row count:** 3,049

| Column | SQL Type | Length | Count | Nulls | Unique | Min | Max | Sample |
|---------|-----------|---------|--------|--------|---------|-----|-----|---------|
| `product_key` | BIGINT | 8 | 3,049 | 0 | 3,049 | 1.0 | 3049.0 | [1, 2, 3] |
| `cat_id` | VARCHAR | 255 | 3,049 | 0 | 3 | nan | nan | ['HOBBIES', 'HOUSEHOLD', 'FOODS'] |
| `dept_id` | VARCHAR | 255 | 3,049 | 0 | 7 | nan | nan | ['HOBBIES_1', 'HOBBIES_2', 'HOUSEHOLD_1'] |
| `item_id` | VARCHAR | 255 | 3,049 | 0 | 3,049 | nan | nan | ['HOBBIES_1_047', 'HOBBIES_1_050', 'HOBBIES_1_137'] |

---
## `dim_sell_prices`

**Row count:** 6,841,121

| Column | SQL Type | Length | Count | Nulls | Unique | Min | Max | Sample |
|---------|-----------|---------|--------|--------|---------|-----|-----|---------|
| `sell_price_key` | BIGINT | 8 | 6,841,121 | 0 | 6,841,121 | 1.0 | 6841121.0 | [1, 2, 3] |
| `store_key` | BIGINT | 8 | 6,841,121 | 0 | 10 | 1.0 | 10.0 | [6, 1, 4] |
| `product_key` | BIGINT | 8 | 6,841,121 | 0 | 3,049 | 1.0 | 3049.0 | [546, 1334, 2466] |
| `wm_yr_wk` | BIGINT | 8 | 6,841,121 | 0 | 282 | 11101.0 | 11621.0 | [11327, 11329, 11332] |
| `sell_price` | DOUBLE | 8 | 6,841,121 | 0 | 1,048 | 0.01 | 107.32 | [8.26, 3.97, 4.34] |

---
## `dim_store`

**Row count:** 10

| Column | SQL Type | Length | Count | Nulls | Unique | Min | Max | Sample |
|---------|-----------|---------|--------|--------|---------|-----|-----|---------|
| `store_key` | BIGINT | 8 | 10 | 0 | 10 | 1.0 | 10.0 | [1, 2, 3] |
| `store_id` | VARCHAR | 255 | 10 | 0 | 10 | nan | nan | ['CA_3', 'TX_2', 'WI_2'] |
| `state_id` | VARCHAR | 255 | 10 | 0 | 3 | nan | nan | ['CA', 'TX', 'WI'] |

---
## `dq_results`

**Row count:** 58,574

| Column | SQL Type | Length | Count | Nulls | Unique | Min | Max | Sample |
|---------|-----------|---------|--------|--------|---------|-----|-----|---------|
| `truth_source` | VARCHAR | 255 | 58,574 | 0 | 5 | nan | nan | ['calendar.csv', 'sales_train_evaluation.csv', 'sales_train_validation.csv'] |
| `target_table` | VARCHAR | 255 | 58,574 | 0 | 10 | nan | nan | ['calendar', 'dim_calendar', 'sales_train_evaluation'] |
| `layer` | VARCHAR | 255 | 58,574 | 0 | 3 | nan | nan | ['L0', 'L1', 'L2'] |
| `column_name` | VARCHAR | 255 | 58,574 | 16 | 1,996 | nan | nan | ['d', 'date', 'event_name_1'] |
| `metric_type` | VARCHAR | 255 | 58,574 | 0 | 7 | nan | nan | ['row_count', 'distinct_count', 'dtype'] |
| `dtype_truth` | VARCHAR | 255 | 58,574 | 58 | 3 | nan | nan | ['INTEGER', 'VARCHAR', 'DOUBLE'] |
| `dtype_actual` | VARCHAR | 255 | 58,574 | 11,496 | 4 | nan | nan | ['INTEGER', 'VARCHAR', 'DATETIME'] |
| `truth_value` | VARCHAR | 255 | 58,574 | 58 | 2,275 | nan | nan | ['1969.0', '<NA>', '0.0'] |
| `actual_value` | VARCHAR | 255 | 58,574 | 11,496 | 2,289 | nan | nan | ['1969.0', '<NA>', '0.0'] |
| `diff` | DOUBLE | 8 | 58,574 | 19,413 | 3 | -3.725290298461914e-09 | 18908781.0 | [0.0, 18908781.0, -3.725290298461914e-09] |
| `allowed_abs` | DOUBLE | 8 | 58,574 | 9,836 | 2,274 | 0.0 | 3893604664.55 | [98.45, 0.0, 1.5] |
| `tolerance_pct` | DOUBLE | 8 | 58,574 | 9,786 | 1 | 0.05 | 0.05 | [0.05] |
| `result` | VARCHAR | 255 | 58,574 | 0 | 3 | nan | nan | ['PASS', 'SKIPPED', 'FAIL'] |

---
## `dq_truths`

**Row count:** 23,417

| Column | SQL Type | Length | Count | Nulls | Unique | Min | Max | Sample |
|---------|-----------|---------|--------|--------|---------|-----|-----|---------|
| `source` | VARCHAR | 255 | 23,417 | 0 | 5 | None | None | ['sales_train_evaluation.csv', 'calendar.csv', 'sell_prices.csv'] |
| `table_name` | VARCHAR | 255 | 23,417 | 0 | 5 | None | None | ['sales_train_evaluation', 'calendar', 'sell_prices'] |
| `column_name` | VARCHAR | 255 | 23,417 | 5 | 1,990 | None | None | ['id', 'item_id', 'dept_id'] |
| `metric_type` | VARCHAR | 255 | 23,417 | 0 | 7 | None | None | ['row_count', 'null_count', 'distinct_count'] |
| `dtype` | VARCHAR | 255 | 23,417 | 0 | 3 | None | None | ['INTEGER', 'VARCHAR', 'DOUBLE'] |
| `value_int` | DOUBLE | 8 | 23,417 | 15,586 | 75 | 0.0 | 6841121.0 | [30490.0, 0.0, 3049.0] |
| `value_float` | DOUBLE | 8 | 23,417 | 11,744 | 2,244 | 0.0 | 77872093291.0 | [32631.0, 0.0, 360.0] |
| `value_bool` | UNKNOWN |  | 23,417 | 23,417 | 0 | <NA> | <NA> | [] |
| `value_date` | UNKNOWN |  | 23,417 | 23,417 | 0 | <NA> | <NA> | [] |
| `value_str` | VARCHAR | 255 | 23,417 | 19,504 | 3 | None | None | ['VARCHAR', 'INTEGER', 'DOUBLE'] |

---
## `dq_truths_sql`

**Row count:** 47,304

| Column | SQL Type | Length | Count | Nulls | Unique | Min | Max | Sample |
|---------|-----------|---------|--------|--------|---------|-----|-----|---------|
| `source` | VARCHAR | 255 | 47,304 | 0 | 3 | None | None | ['L0_forecast_accuracy', 'L1_forecast_accuracy', 'L2_forecast_accuracy'] |
| `table_name` | VARCHAR | 255 | 47,304 | 0 | 18 | None | None | ['calendar', 'sales_train_evaluation', 'sales_train_validation'] |
| `column_name` | VARCHAR | 255 | 47,304 | 22 | 2,039 | None | None | ['date', 'wm_yr_wk', 'weekday'] |
| `metric_type` | VARCHAR | 255 | 47,304 | 0 | 7 | None | None | ['row_count', 'null_count', 'distinct_count'] |
| `dtype` | VARCHAR | 255 | 47,304 | 0 | 5 | None | None | ['INTEGER', 'DATETIME', 'VARCHAR'] |
| `value_int` | DOUBLE | 8 | 47,304 | 31,466 | 88 | 0.0 | 18939271.0 | [1969.0, 0.0, 282.0] |
| `value_float` | DOUBLE | 8 | 47,304 | 23,758 | 2,294 | -12.15 | 64814124108354.0 | [22342413.0, 11101.0, 11621.0] |
| `value_bool` | UNKNOWN |  | 47,304 | 47,304 | 0 | <NA> | <NA> | [] |
| `value_date` | UNKNOWN |  | 47,304 | 47,304 | 0 | <NA> | <NA> | [] |
| `value_str` | VARCHAR | 255 | 47,304 | 39,388 | 7 | None | None | ['DATETIME', '2011-01-29', '2016-06-19'] |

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
| `store_key` | BIGINT | 8 | 30,490 | 0 | 10 | 1 | 10 | [6, 8, 1] |
| `product_key` | BIGINT | 8 | 30,490 | 0 | 3,049 | 1 | 3049 | [546, 1334, 2465] |

---
## `l2_sales_long`

**Row count:** 18,939,271

| Column | SQL Type | Length | Count | Nulls | Unique | Min | Max | Sample |
|---------|-----------|---------|--------|--------|---------|-----|-----|---------|
| `product_key` | BIGINT | 8 | 18,939,271 | 0 | 3,049 | 1.0 | 3049.0 | [1485, 1112, 359] |
| `store_key` | BIGINT | 8 | 18,939,271 | 0 | 10 | 1.0 | 10.0 | [3, 1, 9] |
| `date_key` | BIGINT | 8 | 18,939,271 | 0 | 1,941 | 1.0 | 1941.0 | [299, 644, 702] |
| `sell_price_key` | BIGINT | 8 | 18,939,271 | 0 | 5,110,257 | 1.0 | 6841121.0 | [983041, 983042, 983043] |
| `sales` | BIGINT | 8 | 18,939,271 | 0 | 418 | 1.0 | 763.0 | [5, 3, 2] |
| `sales_value` | DOUBLE | 8 | 18,939,271 | 0 | 10,392 | 0.01 | 2164.3199999999997 | [5.0, 3.0, 2.0] |

---
## `l2_sales_long_extended`

**Row count:** 71,163,660

| Column | SQL Type | Length | Count | Nulls | Unique | Min | Max | Sample |
|---------|-----------|---------|--------|--------|---------|-----|-----|---------|
| `date` | UNKNOWN |  | 71,163,660 | 0 | 2,334 | None | None | [Timestamp('2011-01-29 00:00:00'), Timestamp('2011-01-30 00:00:00'), Timestamp('2011-01-31 00:00:00')] |
| `date_key` | BIGINT | 8 | 71,163,660 | 0 | 2,334 | 1 | 2334 | [1, 2, 3] |
| `product_key` | BIGINT | 8 | 71,163,660 | 0 | 3,049 | 1 | 3049 | [1, 2, 3] |
| `store_key` | BIGINT | 8 | 71,163,660 | 0 | 10 | 1 | 10 | [1, 2, 3] |
| `sales` | BIGINT | 8 | 71,163,660 | 0 | 419 | 0 | 763 | [0, 1, 3] |
| `is_forecast_window` | BOOLEAN | 1 | 71,163,660 | 0 | 2 | False | True | [False, True] |
| `fc_naive` | DOUBLE | 8 | 71,163,660 | 30,490 | 419 | 0.0 | 763.0 | [0.0, 1.0, 3.0] |
| `fc_snaive` | DOUBLE | 8 | 71,163,660 | 11,189,830 | 478 | 0.0 | 763.0 | [0.0, 1.0, 3.0] |
| `fc_r3m` | DOUBLE | 8 | 71,163,660 | 30,490 | 49,969 | 0.0 | 398.0 | [0.0, 0.011111111111111112, 0.022222222222222223] |
| `fc_r12m` | DOUBLE | 8 | 71,163,660 | 30,490 | 405,307 | 0.0 | 398.0 | [0.0, 0.0027397260273972603, 0.005479452054794521] |
| `fc_drift` | DOUBLE | 8 | 71,163,660 | 60,980 | 804,488 | -36.0 | 763.6830031282586 | [0.0, 1.0021276595744681, 1.0021231422505308] |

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
