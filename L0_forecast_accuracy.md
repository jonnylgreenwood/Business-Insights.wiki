# 🗄️ L0_forecast_accuracy

This page contains table summaries and column profiles.

## 📊 Database Tables

| Table | Row Count |
|--------|------------|
| `calendar` | 1,969 |
| `sales_train_evaluation` | 30,490 |
| `sales_train_validation` | 30,490 |
| `sample_submission` | 60,980 |
| `sell_prices` | 6,841,121 |

---
## `calendar`

**Row count:** 1,969

| Column | SQL Type | Length | Count | Nulls | Unique | Min | Max | Sample |
|---------|-----------|---------|--------|--------|---------|-----|-----|---------|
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
## `sales_train_evaluation`

**Row count:** 30,490

| Column | SQL Type | Length | Count | Nulls | Unique | Min | Max | Sample |
|---------|-----------|---------|--------|--------|---------|-----|-----|---------|
| `d_1 → d_1941` | BIGINT | 8 | varies | varies | ~ | 0 | max per day | 1941 sequential daily columns |
| `id` | VARCHAR | 255 | 30,490 | 0 | 30,490 | None | None | ['HOBBIES_1_001_CA_1_evaluation', 'HOBBIES_1_002_CA_1_evaluation', 'HOBBIES_1_003_CA_1_evaluation'] |
| `item_id` | VARCHAR | 255 | 30,490 | 0 | 3,049 | None | None | ['HOBBIES_1_001', 'HOBBIES_1_002', 'HOBBIES_1_003'] |
| `dept_id` | VARCHAR | 255 | 30,490 | 0 | 7 | None | None | ['HOBBIES_1', 'HOBBIES_2', 'HOUSEHOLD_1'] |
| `cat_id` | VARCHAR | 255 | 30,490 | 0 | 3 | None | None | ['HOBBIES', 'HOUSEHOLD', 'FOODS'] |
| `store_id` | VARCHAR | 255 | 30,490 | 0 | 10 | None | None | ['CA_1', 'CA_2', 'CA_3'] |
| `state_id` | VARCHAR | 255 | 30,490 | 0 | 3 | None | None | ['CA', 'TX', 'WI'] |

---
## `sales_train_validation`

**Row count:** 30,490

| Column | SQL Type | Length | Count | Nulls | Unique | Min | Max | Sample |
|---------|-----------|---------|--------|--------|---------|-----|-----|---------|
| `d_1 → d_1913` | BIGINT | 8 | varies | varies | ~ | 0 | max per day | 1913 sequential daily columns |
| `id` | VARCHAR | 255 | 30,490 | 0 | 30,490 | None | None | ['HOBBIES_1_001_CA_1_validation', 'HOBBIES_1_002_CA_1_validation', 'HOBBIES_1_003_CA_1_validation'] |
| `item_id` | VARCHAR | 255 | 30,490 | 0 | 3,049 | None | None | ['HOBBIES_1_001', 'HOBBIES_1_002', 'HOBBIES_1_003'] |
| `dept_id` | VARCHAR | 255 | 30,490 | 0 | 7 | None | None | ['HOBBIES_1', 'HOBBIES_2', 'HOUSEHOLD_1'] |
| `cat_id` | VARCHAR | 255 | 30,490 | 0 | 3 | None | None | ['HOBBIES', 'HOUSEHOLD', 'FOODS'] |
| `store_id` | VARCHAR | 255 | 30,490 | 0 | 10 | None | None | ['CA_1', 'CA_2', 'CA_3'] |
| `state_id` | VARCHAR | 255 | 30,490 | 0 | 3 | None | None | ['CA', 'TX', 'WI'] |

---
## `sample_submission`

**Row count:** 60,980

| Column | SQL Type | Length | Count | Nulls | Unique | Min | Max | Sample |
|---------|-----------|---------|--------|--------|---------|-----|-----|---------|
| `id` | VARCHAR | 255 | 60,980 | 0 | 60,980 | nan | nan | ['HOBBIES_1_001_CA_1_validation', 'HOBBIES_1_002_CA_1_validation', 'HOBBIES_1_003_CA_1_validation'] |
| `F1` | BIGINT | 8 | 60,980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F2` | BIGINT | 8 | 60,980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F3` | BIGINT | 8 | 60,980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F4` | BIGINT | 8 | 60,980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F5` | BIGINT | 8 | 60,980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F6` | BIGINT | 8 | 60,980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F7` | BIGINT | 8 | 60,980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F8` | BIGINT | 8 | 60,980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F9` | BIGINT | 8 | 60,980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F10` | BIGINT | 8 | 60,980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F11` | BIGINT | 8 | 60,980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F12` | BIGINT | 8 | 60,980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F13` | BIGINT | 8 | 60,980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F14` | BIGINT | 8 | 60,980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F15` | BIGINT | 8 | 60,980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F16` | BIGINT | 8 | 60,980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F17` | BIGINT | 8 | 60,980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F18` | BIGINT | 8 | 60,980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F19` | BIGINT | 8 | 60,980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F20` | BIGINT | 8 | 60,980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F21` | BIGINT | 8 | 60,980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F22` | BIGINT | 8 | 60,980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F23` | BIGINT | 8 | 60,980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F24` | BIGINT | 8 | 60,980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F25` | BIGINT | 8 | 60,980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F26` | BIGINT | 8 | 60,980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F27` | BIGINT | 8 | 60,980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F28` | BIGINT | 8 | 60,980 | 0 | 1 | 0.0 | 0.0 | [0] |

---
## `sell_prices`

**Row count:** 6,841,121

| Column | SQL Type | Length | Count | Nulls | Unique | Min | Max | Sample |
|---------|-----------|---------|--------|--------|---------|-----|-----|---------|
| `store_id` | VARCHAR | 255 | 6,841,121 | 0 | 10 | nan | nan | ['CA_1', 'CA_2', 'CA_3'] |
| `item_id` | VARCHAR | 255 | 6,841,121 | 0 | 3,049 | nan | nan | ['HOBBIES_1_001', 'HOBBIES_1_002', 'HOBBIES_1_003'] |
| `wm_yr_wk` | BIGINT | 8 | 6,841,121 | 0 | 282 | 11101.0 | 11621.0 | [11325, 11326, 11327] |
| `sell_price` | DOUBLE | 8 | 6,841,121 | 0 | 1,048 | 0.01 | 107.32 | [9.58, 8.26, 8.38] |

---
