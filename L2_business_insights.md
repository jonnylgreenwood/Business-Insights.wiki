# 🗄️ L2_business_insights

This page contains table summaries and column profiles.

## 📊 Database Tables

| Table | Row Count |
|--------|------------|
| `calendar_events` | 2,334 |
| `dim_calendar` | 2,334 |
| `dim_calendar_periods` | 978 |
| `dim_product` | 3,049 |
| `dim_sell_prices` | 6,841,121 |
| `dim_store` | 10 |
| `dq_results` | 58,580 |
| `dq_truths` | 23,417 |
| `dq_truths_sql` | 47,270 |
| `l2_sales` | 30,490 |
| `l2_sales_long` | 18,939,271 |
| `l2_sales_long_extended` | 71,163,660 |

---
## `calendar_events`

**Row count:** 2,334

| Column | SQL Type | Length | Count | Nulls | Unique | Min | Max | Sample |
|---------|-----------|---------|--------|--------|---------|-----|-----|---------|
| `date_key` | BIGINT | 8 | 2,334 | 0 | 2,334 | 1.0 | 2334.0 | [1, 2, 3] |
| `date` | UNKNOWN |  | 2,334 | 0 | 2,334 | nan | nan | [Timestamp('2011-01-29 00:00:00'), Timestamp('2011-01-30 00:00:00'), Timestamp('2011-01-31 00:00:00')] |
| `month` | BIGINT | 8 | 2,334 | 0 | 12 | 1.0 | 12.0 | [1, 2, 3] |
| `weekday_index` | BIGINT | 8 | 2,334 | 0 | 8 | 0.0 | 7.0 | [1, 2, 3] |
| `is_superbowl` | INTEGER | 4 | 2,334 | 0 | 2 | 0.0 | 1.0 | [0, 1] |
| `is_valentines` | INTEGER | 4 | 2,334 | 0 | 2 | 0.0 | 1.0 | [0, 1] |
| `is_presidents_day` | INTEGER | 4 | 2,334 | 0 | 2 | 0.0 | 1.0 | [0, 1] |
| `is_easter` | INTEGER | 4 | 2,334 | 0 | 2 | 0.0 | 1.0 | [0, 1] |
| `is_cinco_de_mayo` | INTEGER | 4 | 2,334 | 0 | 2 | 0.0 | 1.0 | [0, 1] |
| `is_orthodox_easter` | INTEGER | 4 | 2,334 | 0 | 2 | 0.0 | 1.0 | [0, 1] |
| `is_independence_day` | INTEGER | 4 | 2,334 | 0 | 2 | 0.0 | 1.0 | [0, 1] |
| `is_new_year` | INTEGER | 4 | 2,334 | 0 | 2 | 0.0 | 1.0 | [0, 1] |
| `is_christmas` | INTEGER | 4 | 2,334 | 0 | 2 | 0.0 | 1.0 | [0, 1] |
| `is_black_friday` | INTEGER | 4 | 2,334 | 0 | 2 | 0.0 | 1.0 | [0, 1] |
| `is_month_end` | INTEGER | 4 | 2,334 | 0 | 2 | 0.0 | 1.0 | [1, 0] |
| `is_month_start` | INTEGER | 4 | 2,334 | 0 | 2 | 0.0 | 1.0 | [0, 1] |
| `is_weekend` | INTEGER | 4 | 2,334 | 0 | 2 | 0.0 | 1.0 | [1, 0] |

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
## `dim_calendar_periods`

**Row count:** 978

| Column | SQL Type | Length | Count | Nulls | Unique | Min | Max | Sample |
|---------|-----------|---------|--------|--------|---------|-----|-----|---------|
| `period` | VARCHAR | 255 | 978 | 0 | 7 | None | None | ['Current Month', 'Current Year', 'Prior Month'] |
| `date` | UNKNOWN |  | 978 | 0 | 508 | None | None | [Timestamp('2016-05-01 00:00:00'), Timestamp('2016-05-02 00:00:00'), Timestamp('2016-05-03 00:00:00')] |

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
| `store_key` | BIGINT | 8 | 6,841,121 | 0 | 10 | 1.0 | 10.0 | [6, 5, 3] |
| `product_key` | BIGINT | 8 | 6,841,121 | 0 | 3,049 | 1.0 | 3049.0 | [431, 54, 1988] |
| `wm_yr_wk` | BIGINT | 8 | 6,841,121 | 0 | 282 | 11101.0 | 11621.0 | [11619, 11312, 11144] |
| `sell_price` | DOUBLE | 8 | 6,841,121 | 0 | 1,048 | 0.01 | 107.32 | [3.97, 1.64, 7.97] |

---
## `dim_store`

**Row count:** 10

| Column | SQL Type | Length | Count | Nulls | Unique | Min | Max | Sample |
|---------|-----------|---------|--------|--------|---------|-----|-----|---------|
| `store_key` | BIGINT | 8 | 10 | 0 | 10 | 1.0 | 10.0 | [1, 2, 3] |
| `store_id` | VARCHAR | 255 | 10 | 0 | 10 | nan | nan | ['CA_3', 'TX_2', 'TX_1'] |
| `state_id` | VARCHAR | 255 | 10 | 0 | 3 | nan | nan | ['CA', 'TX', 'WI'] |

---
## `dq_results`

**Row count:** 58,580

| Column | SQL Type | Length | Count | Nulls | Unique | Min | Max | Sample |
|---------|-----------|---------|--------|--------|---------|-----|-----|---------|
| `truth_source` | VARCHAR | 255 | 58,580 | 0 | 5 | nan | nan | ['calendar.csv', 'sales_train_evaluation.csv', 'sales_train_validation.csv'] |
| `target_table` | VARCHAR | 255 | 58,580 | 0 | 10 | nan | nan | ['calendar', 'dim_calendar', 'sales_train_evaluation'] |
| `layer` | VARCHAR | 255 | 58,580 | 0 | 3 | nan | nan | ['L0', 'L1', 'L2'] |
| `column_name` | VARCHAR | 255 | 58,580 | 16 | 1,997 | nan | nan | ['d', 'date', 'event_name_1'] |
| `metric_type` | VARCHAR | 255 | 58,580 | 0 | 7 | nan | nan | ['row_count', 'distinct_count', 'dtype'] |
| `dtype_truth` | VARCHAR | 255 | 58,580 | 64 | 3 | nan | nan | ['INTEGER', 'VARCHAR', 'DOUBLE'] |
| `dtype_actual` | VARCHAR | 255 | 58,580 | 11,496 | 5 | nan | nan | ['INTEGER', 'VARCHAR', 'DATETIME'] |
| `truth_value` | VARCHAR | 255 | 58,580 | 64 | 2,275 | nan | nan | ['1969.0', '<NA>', '0.0'] |
| `actual_value` | VARCHAR | 255 | 58,580 | 11,496 | 2,302 | nan | nan | ['1969.0', '<NA>', '0.0'] |
| `diff` | DOUBLE | 8 | 58,580 | 19,419 | 10 | -1.0 | 18908781.0 | [0.0, 365.0, 2382.0] |
| `allowed_abs` | DOUBLE | 8 | 58,580 | 9,842 | 2,274 | 0.0 | 3893604664.55 | [98.45, 0.0, 1.5] |
| `tolerance_pct` | DOUBLE | 8 | 58,580 | 9,788 | 1 | 0.05 | 0.05 | [0.05] |
| `result` | VARCHAR | 255 | 58,580 | 0 | 3 | nan | nan | ['PASS', 'SKIPPED', 'FAIL'] |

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

**Row count:** 47,270

| Column | SQL Type | Length | Count | Nulls | Unique | Min | Max | Sample |
|---------|-----------|---------|--------|--------|---------|-----|-----|---------|
| `source` | VARCHAR | 255 | 47,270 | 0 | 3 | None | None | ['L0_business_insights', 'L1_business_insights', 'L2_business_insights'] |
| `table_name` | VARCHAR | 255 | 47,270 | 0 | 16 | None | None | ['calendar', 'sales_train_evaluation', 'sales_train_validation'] |
| `column_name` | VARCHAR | 255 | 47,270 | 20 | 2,029 | None | None | ['date', 'wm_yr_wk', 'weekday'] |
| `metric_type` | VARCHAR | 255 | 47,270 | 0 | 7 | None | None | ['row_count', 'null_count', 'distinct_count'] |
| `dtype` | VARCHAR | 255 | 47,270 | 0 | 5 | None | None | ['INTEGER', 'DATETIME', 'VARCHAR'] |
| `value_int` | DOUBLE | 8 | 47,270 | 31,446 | 101 | 0.0 | 71163660.0 | [1969.0, 0.0, 282.0] |
| `value_float` | DOUBLE | 8 | 47,270 | 23,742 | 2,290 | -36.0 | 64771873779299.0 | [22342413.0, 11101.0, 11621.0] |
| `value_bool` | UNKNOWN |  | 47,270 | 47,270 | 0 | <NA> | <NA> | [] |
| `value_date` | UNKNOWN |  | 47,270 | 47,270 | 0 | <NA> | <NA> | [] |
| `value_str` | VARCHAR | 255 | 47,270 | 39,356 | 10 | None | None | ['DATETIME', '2011-01-29', '2016-06-19'] |

---
## `l2_sales`

**Row count:** 30,490

| Column | SQL Type | Length | Count | Nulls | Unique | Min | Max | Sample |
|---------|-----------|---------|--------|--------|---------|-----|-----|---------|
| `d_1 → d_1941` | BIGINT | 8 | varies | varies | ~ | 0 | max per day | 1941 sequential daily columns |
| `sales_key` | BIGINT | 8 | 30,490 | 0 | 30,490 | 1 | 30490 | [1, 2, 3] |
| `store_key` | BIGINT | 8 | 30,490 | 0 | 10 | 1 | 10 | [6, 8, 1] |
| `product_key` | BIGINT | 8 | 30,490 | 0 | 3,049 | 1 | 3049 | [351, 1722, 1323] |

---
## `l2_sales_long`

**Row count:** 18,939,271

| Column | SQL Type | Length | Count | Nulls | Unique | Min | Max | Sample |
|---------|-----------|---------|--------|--------|---------|-----|-----|---------|
| `product_key` | BIGINT | 8 | 18,939,271 | 0 | 3,049 | 1.0 | 3049.0 | [2703, 1360, 1564] |
| `store_key` | BIGINT | 8 | 18,939,271 | 0 | 10 | 1.0 | 10.0 | [3, 9, 7] |
| `date_key` | BIGINT | 8 | 18,939,271 | 0 | 1,941 | 1.0 | 1941.0 | [44, 392, 1210] |
| `sell_price_key` | BIGINT | 8 | 18,939,271 | 0 | 5,110,257 | 2.0 | 6841121.0 | [491521, 491522, 491523] |
| `sales` | BIGINT | 8 | 18,939,271 | 0 | 418 | 1.0 | 763.0 | [1, 3, 2] |
| `sales_value` | DOUBLE | 8 | 18,939,271 | 0 | 10,392 | 0.01 | 2164.3199999999997 | [2.58, 2.88, 5.97] |

---
## `l2_sales_long_extended`

**Row count:** 71,163,660

| Column | SQL Type | Length | Count | Nulls | Unique | Min | Max | Sample |
|---------|-----------|---------|--------|--------|---------|-----|-----|---------|
| `date` | UNKNOWN |  | 71,163,660 | 0 | 2,334 | None | None | [Timestamp('2011-01-29 00:00:00'), Timestamp('2011-01-30 00:00:00'), Timestamp('2011-01-31 00:00:00')] |
| `date_key` | BIGINT | 8 | 71,163,660 | 0 | 2,334 | 1 | 2334 | [1, 2, 3] |
| `product_key` | BIGINT | 8 | 71,163,660 | 0 | 3,049 | 1 | 3049 | [1, 2, 3] |
| `store_key` | BIGINT | 8 | 71,163,660 | 0 | 10 | 1 | 10 | [1, 2, 3] |
| `sales` | BIGINT | 8 | 71,163,660 | 0 | 419 | 0 | 763 | [5, 2, 4] |
| `is_forecast_window` | BOOLEAN | 1 | 71,163,660 | 0 | 2 | False | True | [False, True] |
| `fc_naive` | DOUBLE | 8 | 71,163,660 | 30,490 | 419 | 0.0 | 763.0 | [5.0, 2.0, 4.0] |
| `fc_snaive` | DOUBLE | 8 | 71,163,660 | 11,189,830 | 478 | 0.0 | 763.0 | [5.0, 2.0, 4.0] |
| `fc_r3m` | DOUBLE | 8 | 71,163,660 | 30,490 | 49,969 | 0.0 | 398.0 | [5.0, 3.5, 3.0] |
| `fc_r12m` | DOUBLE | 8 | 71,163,660 | 30,490 | 405,307 | 0.0 | 398.0 | [5.0, 3.5, 3.0] |
| `fc_drift` | DOUBLE | 8 | 71,163,660 | 60,980 | 804,488 | -36.0 | 763.6830031282586 | [-1.0, 0.5, 3.6666666666666665] |

---
