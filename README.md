# SWYNEX Inventory Lab Asset Submission

This project contains a practice asset-inventory submission for the **Security Analyst Internship - Task 01** fictional lab. It records the assets, services, and event counts derived from the supplied CSV data and documents the assumptions and validation performed.

## Contents

| File | Description |
| --- | --- |
| `original_practice_data.csv` | A separate copy of the 24-record source dataset. |
| `asset_register.csv` | Asset-level summary generated from the source data. |
| `input_assumptions.csv` | Assumptions, data limitations, and processing rules. |
| `lab_asset_inventory_submission.xlsx` | Workbook containing the asset register, original input, assumptions, and validation log. |
| `validation-template harrison.xlsx` | Validation test cases and pass/fail results. |
| `asset_inventory_summary.pdf` | Submission summary with results and limitations. |

## Asset Summary

| Asset | Owner | Services observed | Event count | High | Medium | Low |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| LAB-01 | Not supplied in source | Consultation, Installation | 8 | 3 | 3 | 2 |
| LAB-02 | Not supplied in source | Consultation, Installation, Repair | 10 | 4 | 0 | 6 |
| LAB-03 | Not supplied in source | Installation, Repair | 6 | 3 | 1 | 2 |

The source contains **24 records**, **6 fields**, **3 distinct assets**, no missing values, no duplicate rows, and no duplicate event IDs.

## Source Fields

The original field names are retained exactly:

- `event_id`
- `asset`
- `service`
- `severity`
- `event_type`
- `decision`

## Assumptions and Limitations

- This is a fictional practice lab; no real systems or accounts were accessed.
- The distinct values in the `asset` field define the asset register.
- Owner information was not supplied. The asset register therefore uses `Not supplied in source` instead of inventing owner names or mappings.
- No numeric units or authoritative value ranges were supplied.
- The observed values are used as test boundaries only, not as an external data-dictionary specification.
- Missing values are preserved and reported; none are present in the supplied input.
- No rows were deleted, deduplicated, or silently modified.
- The referenced `data-dictionary.csv` and `validation-template.csv` files were not included in the workspace. The included workbooks and PDF document a substitute validation process and do not claim to reproduce those missing files.

## Validation

| Test | Condition | Result |
| --- | --- | --- |
| TC-01 | Normal input with 24 complete records and unique event IDs | Pass |
| TC-02 | Empty input | Rejected safely; no asset rows generated |
| TC-03 | Severity value `urgent`, outside the observed categories | Rejected; constraint violation identified |
| TC-04 | Missing required `decision` field | Rejected; missing field identified |
