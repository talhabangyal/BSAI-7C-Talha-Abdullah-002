| file | what | how | rule | affected |
| --- | --- | --- | --- | --- |
| district_health | Aggregate row D00 & key typos | GeoJSON join check | Drop D00, uppercase & strip spaces | 3 rows |
| lab_batches | Duplicate batch_id & machine casing | duplicated() + value_counts() | Drop dup batch_id; normalize Cobas-c501 | 1 row, 2 labels |
| screening_panel | Mixed ISO and DD/MM/YYYY visit_date | Two-format parse | Parse %Y-%m-%d (8,767) and %d/%m/%Y (533) explicitly | 533 rows |
| screening_panel | Dirty categorical spellings (sex, smoking, district_code) | value_counts() | Canonicalize sex (F/M), smoking (never/current/former), district_code | all rows |
| screening_panel | Operator codes (-1, 9999, -9, 999, 0) & dbp>=sbp & bmi outside 12-70 | code_scan() + range checks | Replace with NaN (never average codes) | 602 cells |
| screening_panel | 300 surplus patient_id rows (60 conflicting) | duplicate_report(patient_id) | Keep latest visit_dt per patient_id -> 9,000 rows | 300 rows |
