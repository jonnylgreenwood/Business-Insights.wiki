# 📊 Table Profile: `dim_calendar`

**Database:** `L1_forecast_accuracy`  
**Row count:** 1,969

| Column | Type | Count | Nulls | Unique | Min | Max | Sample |
|---------|------|--------|--------|---------|-----|-----|---------|
| `date` | datetime64[us] | 1969 | 0 | 1969 | nan | nan | [Timestamp('2011-01-29 00:00:00'), Timestamp('2011-01-30 00:00:00'), Timestamp('2011-01-31 00:00:00')] |
| `wm_yr_wk` | int64 | 1969 | 0 | 282 | 11101.0 | 11621.0 | [11101, 11101, 11101] |
| `weekday` | object | 1969 | 0 | 7 | nan | nan | ['Saturday', 'Sunday', 'Monday'] |
| `wday` | int64 | 1969 | 0 | 7 | 1.0 | 7.0 | [1, 2, 3] |
| `month` | int64 | 1969 | 0 | 12 | 1.0 | 12.0 | [1, 1, 1] |
| `year` | int64 | 1969 | 0 | 6 | 2011.0 | 2016.0 | [2011, 2011, 2011] |
| `d` | object | 1969 | 0 | 1969 | nan | nan | ['d_1', 'd_2', 'd_3'] |
| `event_name_1` | object | 1969 | 1807 | 30 | nan | nan | ['SuperBowl', 'ValentinesDay', 'PresidentsDay'] |
| `event_type_1` | object | 1969 | 1807 | 4 | nan | nan | ['Sporting', 'Cultural', 'National'] |
| `event_name_2` | object | 1969 | 1964 | 4 | nan | nan | ['Easter', 'Cinco De Mayo', 'OrthodoxEaster'] |
| `event_type_2` | object | 1969 | 1964 | 2 | nan | nan | ['Cultural', 'Cultural', 'Religious'] |
| `snap_CA` | int64 | 1969 | 0 | 2 | 0.0 | 1.0 | [0, 0, 0] |
| `snap_TX` | int64 | 1969 | 0 | 2 | 0.0 | 1.0 | [0, 0, 0] |
| `snap_WI` | int64 | 1969 | 0 | 2 | 0.0 | 1.0 | [0, 0, 0] |
