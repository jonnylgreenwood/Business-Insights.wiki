# 🗄️ L2_forecast_accuracy

This page contains table summaries and column profiles.

## 📊 Database Tables

| Table | Row Count |
|--------|------------|
| `dim_calendar` | 1,969 |
| `dim_event` | 167 |
| `dim_product` | 3,049 |
| `dim_sell_prices` | 6,841,121 |
| `dim_snap` | 5,907 |
| `dim_store` | 10 |
| `l2_sales_long` | 18,939,271 |
| `meta_all_columns` | 5,889 |
| `meta_all_tables` | 11 |

---
## `dim_calendar`

**Row count:** 1,969

| Column | Type | Count | Nulls | Unique | Min | Max | Sample |
|---------|------|--------|--------|---------|-----|-----|---------|
| `date` | datetime64[us] | 1969 | 0 | 1969 | nan | nan | [Timestamp('2011-01-29 00:00:00'), Timestamp('2011-01-30 00:00:00'), Timestamp('2011-01-31 00:00:00')] |
| `wm_yr_wk` | int64 | 1969 | 0 | 282 | 11101.0 | 11621.0 | [11101, 11102, 11103] |
| `weekday` | object | 1969 | 0 | 7 | nan | nan | ['Saturday', 'Sunday', 'Monday'] |
| `wday` | int64 | 1969 | 0 | 7 | 1.0 | 7.0 | [1, 2, 3] |
| `month` | int64 | 1969 | 0 | 12 | 1.0 | 12.0 | [1, 2, 3] |
| `year` | int64 | 1969 | 0 | 6 | 2011.0 | 2016.0 | [2011, 2012, 2013] |
| `d` | object | 1969 | 0 | 1969 | nan | nan | ['d_1', 'd_2', 'd_3'] |
| `event_name_1` | object | 1969 | 1807 | 30 | nan | nan | ['SuperBowl', 'ValentinesDay', 'PresidentsDay'] |
| `event_type_1` | object | 1969 | 1807 | 4 | nan | nan | ['Sporting', 'Cultural', 'National'] |
| `event_name_2` | object | 1969 | 1964 | 4 | nan | nan | ['Easter', 'Cinco De Mayo', 'OrthodoxEaster'] |
| `event_type_2` | object | 1969 | 1964 | 2 | nan | nan | ['Cultural', 'Religious'] |
| `snap_CA` | int64 | 1969 | 0 | 2 | 0.0 | 1.0 | [0, 1] |
| `snap_TX` | int64 | 1969 | 0 | 2 | 0.0 | 1.0 | [0, 1] |
| `snap_WI` | int64 | 1969 | 0 | 2 | 0.0 | 1.0 | [0, 1] |

---
## `dim_event`

**Row count:** 167

| Column | Type | Count | Nulls | Unique | Min | Max | Sample |
|---------|------|--------|--------|---------|-----|-----|---------|
| `date` | datetime64[us] | 167 | 0 | 162 | None | None | [Timestamp('2011-02-06 00:00:00'), Timestamp('2011-02-14 00:00:00'), Timestamp('2011-02-21 00:00:00')] |
| `event_name` | object | 167 | 0 | 30 | None | None | ['SuperBowl', 'ValentinesDay', 'PresidentsDay'] |
| `event_type` | object | 167 | 0 | 4 | None | None | ['Sporting', 'Cultural', 'National'] |

---
## `dim_product`

**Row count:** 3,049

| Column | Type | Count | Nulls | Unique | Min | Max | Sample |
|---------|------|--------|--------|---------|-----|-----|---------|
| `product_key` | int64 | 3049 | 0 | 3049 | 1.0 | 3049.0 | [1, 2, 3] |
| `category_id` | object | 3049 | 0 | 3 | nan | nan | ['HOBBIES', 'HOUSEHOLD', 'FOODS'] |
| `department_id` | object | 3049 | 0 | 7 | nan | nan | ['HOBBIES_1', 'HOBBIES_2', 'HOUSEHOLD_1'] |
| `product_id` | object | 3049 | 0 | 3049 | nan | nan | ['HOBBIES_1_056', 'HOBBIES_1_069', 'HOBBIES_1_076'] |

---
## `dim_sell_prices`

**Row count:** 6,841,121

| Column | Type | Count | Nulls | Unique | Min | Max | Sample |
|---------|------|--------|--------|---------|-----|-----|---------|
| `store_id` | object | 6841121 | 0 | 10 | nan | nan | ['CA_2', 'CA_3', 'CA_4'] |
| `product_id` | object | 6841121 | 0 | 3049 | nan | nan | ['HOUSEHOLD_1_326', 'HOUSEHOLD_1_327', 'HOUSEHOLD_1_329'] |
| `week_id` | int64 | 6841121 | 0 | 282 | 11101.0 | 11621.0 | [11452, 11521, 11611] |
| `sell_price` | float64 | 6841121 | 0 | 1048 | 0.01 | 107.32 | [4.88, 0.97, 4.97] |

---
## `dim_snap`

**Row count:** 5,907

| Column | Type | Count | Nulls | Unique | Min | Max | Sample |
|---------|------|--------|--------|---------|-----|-----|---------|
| `date` | datetime64[us] | 5907 | 0 | 1969 | nan | nan | [Timestamp('2011-01-29 00:00:00'), Timestamp('2011-01-30 00:00:00'), Timestamp('2011-01-31 00:00:00')] |
| `state` | object | 5907 | 0 | 3 | nan | nan | ['CA', 'TX', 'WI'] |
| `snap_flag` | int64 | 5907 | 0 | 2 | 0.0 | 1.0 | [0, 1] |

---
## `dim_store`

**Row count:** 10

| Column | Type | Count | Nulls | Unique | Min | Max | Sample |
|---------|------|--------|--------|---------|-----|-----|---------|
| `store_key` | int64 | 10 | 0 | 10 | 1.0 | 10.0 | [1, 2, 3] |
| `store_id` | object | 10 | 0 | 10 | nan | nan | ['TX_1', 'WI_3', 'WI_2'] |
| `state_id` | object | 10 | 0 | 3 | nan | nan | ['TX', 'WI', 'CA'] |

---
## `l2_sales_long`

**Row count:** 18,939,271

| Column | Type | Count | Nulls | Unique | Min | Max | Sample |
|---------|------|--------|--------|---------|-----|-----|---------|
| `product_id` | object | 18939271 | 0 | 3049 | nan | nan | ['HOBBIES_1_001', 'HOBBIES_1_002', 'HOBBIES_1_003'] |
| `store_id` | object | 18939271 | 0 | 10 | nan | nan | ['CA_1', 'CA_2', 'CA_3'] |
| `d` | object | 18939271 | 0 | 1941 | nan | nan | ['d_902', 'd_917', 'd_919'] |
| `sales` | int64 | 18939271 | 0 | 418 | 1.0 | 763.0 | [1, 2, 3] |

---
## `meta_all_columns`

**Row count:** 5,889

| Column | Type | Count | Nulls | Unique | Min | Max | Sample |
|---------|------|--------|--------|---------|-----|-----|---------|
| `database_name` | object | 5889 | 0 | 2 | None | None | ['l0', 'l1'] |
| `schema_name` | object | 5889 | 0 | 1 | None | None | ['main'] |
| `table_name` | object | 5889 | 0 | 11 | None | None | ['calendar', 'sales_train_evaluation', 'sales_train_validation'] |
| `column_name` | object | 5889 | 0 | 1996 | None | None | ['date', 'wm_yr_wk', 'weekday'] |
| `data_type` | object | 5889 | 0 | 4 | None | None | ['DATE', 'BIGINT', 'VARCHAR'] |
| `is_nullable` | bool | 5889 | 0 | 1 | True | True | [True] |
| `column_index` | int32 | 5889 | 0 | 1949 | 1 | 1949 | [1, 2, 3] |

---
## `meta_all_tables`

**Row count:** 11

| Column | Type | Count | Nulls | Unique | Min | Max | Sample |
|---------|------|--------|--------|---------|-----|-----|---------|
| `database_name` | object | 11 | 0 | 2 | nan | nan | ['l0', 'l1'] |
| `schema_name` | object | 11 | 0 | 1 | nan | nan | ['main'] |
| `table_name` | object | 11 | 0 | 11 | nan | nan | ['calendar', 'sales_train_evaluation', 'sales_train_validation'] |
| `n_columns` | int64 | 11 | 0 | 8 | 2.0 | 1949.0 | [14, 1947, 1919] |

---
