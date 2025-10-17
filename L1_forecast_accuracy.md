# 🗄️ L1_forecast_accuracy

This page contains table summaries and column profiles.

## 📊 Database Tables

| Table | Row Count |
|--------|------------|
| `dim_calendar` | 1,969 |
| `dim_calendar_keys` | 1,969 |
| `dim_product` | 3,049 |
| `dim_product_keys` | 3,049 |
| `dim_sell_prices` | 6,841,121 |
| `dim_store` | 10 |
| `dim_store_keys` | 10 |
| `fact_sales_with_keys` | 18,939,271 |
| `l1_sales` | 30,490 |
| `l1_sales_long` | 18,939,271 |

---
## `dim_calendar`

**Row count:** 1,969

| Column | Type | Count | Nulls | Unique | Min | Max | Sample |
|---------|------|--------|--------|---------|-----|-----|---------|
| `date_key` | int64 | 1969 | 0 | 1969 | 1.0 | 1969.0 | [1, 2, 3] |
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
## `dim_calendar_keys`

**Row count:** 1,969

| Column | Type | Count | Nulls | Unique | Min | Max | Sample |
|---------|------|--------|--------|---------|-----|-----|---------|
| `date_key` | int64 | 1969 | 0 | 1969 | 1.0 | 1969.0 | [1, 2, 3] |
| `date` | datetime64[us] | 1969 | 0 | 1969 | nan | nan | [Timestamp('2011-01-29 00:00:00'), Timestamp('2011-01-30 00:00:00'), Timestamp('2011-01-31 00:00:00')] |
| `wm_yr_wk` | int64 | 1969 | 0 | 282 | 11101.0 | 11621.0 | [11101, 11102, 11103] |
| `weekday` | object | 1969 | 0 | 7 | nan | nan | ['Saturday', 'Sunday', 'Monday'] |
| `month` | int64 | 1969 | 0 | 12 | 1.0 | 12.0 | [1, 2, 3] |
| `year` | int64 | 1969 | 0 | 6 | 2011.0 | 2016.0 | [2011, 2012, 2013] |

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
## `dim_product_keys`

**Row count:** 3,049

| Column | Type | Count | Nulls | Unique | Min | Max | Sample |
|---------|------|--------|--------|---------|-----|-----|---------|
| `product_key` | int64 | 3049 | 0 | 3049 | 1.0 | 3049.0 | [1, 2, 3] |
| `product_id` | object | 3049 | 0 | 3049 | nan | nan | ['HOBBIES_1_056', 'HOBBIES_1_069', 'HOBBIES_1_076'] |
| `category_id` | object | 3049 | 0 | 3 | nan | nan | ['HOBBIES', 'HOUSEHOLD', 'FOODS'] |
| `department_id` | object | 3049 | 0 | 7 | nan | nan | ['HOBBIES_1', 'HOBBIES_2', 'HOUSEHOLD_1'] |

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
## `dim_store`

**Row count:** 10

| Column | Type | Count | Nulls | Unique | Min | Max | Sample |
|---------|------|--------|--------|---------|-----|-----|---------|
| `store_key` | int64 | 10 | 0 | 10 | 1.0 | 10.0 | [1, 2, 3] |
| `store_id` | object | 10 | 0 | 10 | nan | nan | ['TX_1', 'WI_3', 'WI_2'] |
| `state_id` | object | 10 | 0 | 3 | nan | nan | ['TX', 'WI', 'CA'] |

---
## `dim_store_keys`

**Row count:** 10

| Column | Type | Count | Nulls | Unique | Min | Max | Sample |
|---------|------|--------|--------|---------|-----|-----|---------|
| `store_key` | int64 | 10 | 0 | 10 | 1.0 | 10.0 | [1, 2, 3] |
| `store_id` | object | 10 | 0 | 10 | nan | nan | ['TX_1', 'WI_3', 'WI_2'] |
| `state_id` | object | 10 | 0 | 3 | nan | nan | ['TX', 'WI', 'CA'] |

---
## `fact_sales_with_keys`

**Row count:** 18,939,271

| Column | Type | Count | Nulls | Unique | Min | Max | Sample |
|---------|------|--------|--------|---------|-----|-----|---------|
| `product_key` | int64 | 18939271 | 0 | 3049 | 1.0 | 3049.0 | [705, 904, 2210] |
| `store_key` | int64 | 18939271 | 0 | 10 | 1.0 | 10.0 | [4, 5, 8] |
| `date_key` | int64 | 18939271 | 0 | 1941 | 1.0 | 1941.0 | [1500, 1507, 1508] |
| `sales` | int64 | 18939271 | 0 | 418 | 1.0 | 763.0 | [1, 3, 2] |
| `product_id` | object | 18939271 | 0 | 3049 | nan | nan | ['FOODS_1_048', 'FOODS_1_049', 'FOODS_1_050'] |
| `store_id` | object | 18939271 | 0 | 10 | nan | nan | ['CA_1', 'CA_2', 'CA_3'] |
| `date_original` | object | 18939271 | 0 | 1941 | nan | nan | ['d_1500', 'd_1507', 'd_1508'] |

---
## `l1_sales`

**Row count:** 30,490

| Column | Type | Count | Nulls | Unique | Min | Max | Sample |
|---------|------|--------|--------|---------|-----|-----|---------|
| `d_1 → d_1941` | BIGINT | varies | varies | ~ | 0 | max per day | 1941 sequential daily columns |
| `store_id` | object | 30490 | 0 | 10 | None | None | ['CA_1', 'CA_2', 'CA_3'] |
| `product_id` | object | 30490 | 0 | 3049 | None | None | ['HOBBIES_1_001', 'HOBBIES_1_002', 'HOBBIES_1_003'] |
| `id` | object | 30490 | 0 | 30490 | None | None | ['HOBBIES_1_001_CA_1_evaluation', 'HOBBIES_1_002_CA_1_evaluation', 'HOBBIES_1_003_CA_1_evaluation'] |
| `item_id` | object | 30490 | 0 | 3049 | None | None | ['HOBBIES_1_001', 'HOBBIES_1_002', 'HOBBIES_1_003'] |
| `dept_id` | object | 30490 | 0 | 7 | None | None | ['HOBBIES_1', 'HOBBIES_2', 'HOUSEHOLD_1'] |
| `cat_id` | object | 30490 | 0 | 3 | None | None | ['HOBBIES', 'HOUSEHOLD', 'FOODS'] |
| `store_id_1` | object | 30490 | 0 | 10 | None | None | ['CA_1', 'CA_2', 'CA_3'] |
| `state_id` | object | 30490 | 0 | 3 | None | None | ['CA', 'TX', 'WI'] |

---
## `l1_sales_long`

**Row count:** 18,939,271

| Column | Type | Count | Nulls | Unique | Min | Max | Sample |
|---------|------|--------|--------|---------|-----|-----|---------|
| `product_id` | object | 18939271 | 0 | 3049 | nan | nan | ['HOBBIES_1_001', 'HOBBIES_1_002', 'HOBBIES_1_003'] |
| `store_id` | object | 18939271 | 0 | 10 | nan | nan | ['CA_1', 'CA_2', 'CA_3'] |
| `d` | object | 18939271 | 0 | 1941 | nan | nan | ['d_902', 'd_917', 'd_919'] |
| `sales` | int64 | 18939271 | 0 | 418 | 1.0 | 763.0 | [1, 2, 3] |

---
