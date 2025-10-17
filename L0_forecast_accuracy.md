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
## `sales_train_evaluation`

**Row count:** 30,490

| Column | Type | Count | Nulls | Unique | Min | Max | Sample |
|---------|------|--------|--------|---------|-----|-----|---------|
| `d_1 → d_1941` | BIGINT | varies | varies | ~ | 0 | max per day | 1941 sequential daily columns |
| `id` | object | 30490 | 0 | 30490 | None | None | ['HOBBIES_1_001_CA_1_evaluation', 'HOBBIES_1_002_CA_1_evaluation', 'HOBBIES_1_003_CA_1_evaluation'] |
| `item_id` | object | 30490 | 0 | 3049 | None | None | ['HOBBIES_1_001', 'HOBBIES_1_002', 'HOBBIES_1_003'] |
| `dept_id` | object | 30490 | 0 | 7 | None | None | ['HOBBIES_1', 'HOBBIES_2', 'HOUSEHOLD_1'] |
| `cat_id` | object | 30490 | 0 | 3 | None | None | ['HOBBIES', 'HOUSEHOLD', 'FOODS'] |
| `store_id` | object | 30490 | 0 | 10 | None | None | ['CA_1', 'CA_2', 'CA_3'] |
| `state_id` | object | 30490 | 0 | 3 | None | None | ['CA', 'TX', 'WI'] |

---
## `sales_train_validation`

**Row count:** 30,490

| Column | Type | Count | Nulls | Unique | Min | Max | Sample |
|---------|------|--------|--------|---------|-----|-----|---------|
| `d_1 → d_1913` | BIGINT | varies | varies | ~ | 0 | max per day | 1913 sequential daily columns |
| `id` | object | 30490 | 0 | 30490 | None | None | ['HOBBIES_1_001_CA_1_validation', 'HOBBIES_1_002_CA_1_validation', 'HOBBIES_1_003_CA_1_validation'] |
| `item_id` | object | 30490 | 0 | 3049 | None | None | ['HOBBIES_1_001', 'HOBBIES_1_002', 'HOBBIES_1_003'] |
| `dept_id` | object | 30490 | 0 | 7 | None | None | ['HOBBIES_1', 'HOBBIES_2', 'HOUSEHOLD_1'] |
| `cat_id` | object | 30490 | 0 | 3 | None | None | ['HOBBIES', 'HOUSEHOLD', 'FOODS'] |
| `store_id` | object | 30490 | 0 | 10 | None | None | ['CA_1', 'CA_2', 'CA_3'] |
| `state_id` | object | 30490 | 0 | 3 | None | None | ['CA', 'TX', 'WI'] |

---
## `sample_submission`

**Row count:** 60,980

| Column | Type | Count | Nulls | Unique | Min | Max | Sample |
|---------|------|--------|--------|---------|-----|-----|---------|
| `id` | object | 60980 | 0 | 60980 | nan | nan | ['HOBBIES_1_001_CA_1_validation', 'HOBBIES_1_002_CA_1_validation', 'HOBBIES_1_003_CA_1_validation'] |
| `F1` | int64 | 60980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F2` | int64 | 60980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F3` | int64 | 60980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F4` | int64 | 60980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F5` | int64 | 60980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F6` | int64 | 60980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F7` | int64 | 60980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F8` | int64 | 60980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F9` | int64 | 60980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F10` | int64 | 60980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F11` | int64 | 60980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F12` | int64 | 60980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F13` | int64 | 60980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F14` | int64 | 60980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F15` | int64 | 60980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F16` | int64 | 60980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F17` | int64 | 60980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F18` | int64 | 60980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F19` | int64 | 60980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F20` | int64 | 60980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F21` | int64 | 60980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F22` | int64 | 60980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F23` | int64 | 60980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F24` | int64 | 60980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F25` | int64 | 60980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F26` | int64 | 60980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F27` | int64 | 60980 | 0 | 1 | 0.0 | 0.0 | [0] |
| `F28` | int64 | 60980 | 0 | 1 | 0.0 | 0.0 | [0] |

---
## `sell_prices`

**Row count:** 6,841,121

| Column | Type | Count | Nulls | Unique | Min | Max | Sample |
|---------|------|--------|--------|---------|-----|-----|---------|
| `store_id` | object | 6841121 | 0 | 10 | nan | nan | ['CA_1', 'CA_2', 'CA_3'] |
| `item_id` | object | 6841121 | 0 | 3049 | nan | nan | ['HOBBIES_1_001', 'HOBBIES_1_002', 'HOBBIES_1_003'] |
| `wm_yr_wk` | int64 | 6841121 | 0 | 282 | 11101.0 | 11621.0 | [11325, 11326, 11327] |
| `sell_price` | float64 | 6841121 | 0 | 1048 | 0.01 | 107.32 | [9.58, 8.26, 8.38] |

---
