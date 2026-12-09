| what | how_detected | rule | rows |
| --- | --- | --- | --- |
| Duplicate district D11 | code.duplicated() | Drop duplicate row keeping first D11 (Kotla) | 1 |
| D21 households 1,000x too small (182) | population/households = 5,940 vs 5.7–7.4 | Repair by multiplying by 1,000 -> 182,000 | 1 |
| Percent-formatted strings in electrification_pct | object dtype with % suffix | Strip % and cast to float; preserve 3 genuine NaNs | 2 |
| Sentinel -1 in district outage_minutes | outage_minutes < 0 | Replace -1 with NaN (22 of 24 usable) | 2 |
| Mixed ISO and DD/MM/YYYY date formats in grid_daily | format=%Y-%m-%d coerce | Explicit two-format parse (%Y-%m-%d then %d/%m/%Y) | 174 |
| Shuffled & duplicate (zone, date) rows in grid_daily | sort_values + duplicated([zone, dt]) | Sort chronologically and drop duplicate keys | 15 |
| Sentinel -1.0 in peak_load_mw | peak_load_mw < 0 | Replace -1.0 with NaN | 46 |
| Cumulative meter counter & 1 meter reset | groupby(zone).diff() < 0 | Difference cumulative_mwh per zone; set 1 negative reset to NaN | 1 |
| Total summary rows mixed with parts (200% sum) | source == All sources | Filter out All sources rows leaving 144 part rows (18m x 8) | 18 |
