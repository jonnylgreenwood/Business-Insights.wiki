# 🗄️ L1_forecast_accuracy

This page contains table summaries and column profiles.

## 📊 Database Tables

| Table | Row Count |
|--------|------------|
| `dim_calendar` | 1,969 |
| `dim_product` | 3,049 |
| `dim_sell_prices` | 6,841,121 |
| `dim_store` | 10 |
| `l1_sales` | 30,490 |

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
## `l1_sales`

**Row count:** 30,490

| Column | SQL Type | Length | Count | Nulls | Unique | Min | Max | Sample |
|---------|-----------|---------|--------|--------|---------|-----|-----|---------|
| `d_1 → d_1941` | BIGINT | 8 | varies | varies | ~ | 0 | max per day | 1941 sequential daily columns |
| `sales_key` | BIGINT | 8 | 30,490 | 0 | 30,490 | 1 | 30490 | [1, 2, 3] |
| `store_key` | BIGINT | 8 | 30,490 | 0 | 10 | 1 | 10 | [6, 8, 1] |
| `product_key` | BIGINT | 8 | 30,490 | 0 | 3,049 | 1 | 3049 | [546, 1334, 2465] |

---
