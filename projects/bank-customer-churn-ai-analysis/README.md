# Bank Customer Churn Analysis — AI Agent Deliverable

## Project purpose

This project documents a segment-level churn analysis prepared by the AI data analyst agent using the supplied Bank Customer Churn files and data notes. It is separate from Eghosa's existing Bank Customer Churn project in the personal portfolio repository. No files from that project were moved here.

## Executive finding

The analysis covers 10,000 customers. 2,037 customers exited, for an overall churn rate of **20.37%**. The workbook includes counts and churn rates by Geography, Gender, Age Groups, Tenure, NumOfProducts, IsActiveMember, and Balance Ranges.

## Deliverables

- [Excel analysis workbook](outputs/Bank_Customer_Churn_Analysis_Updated_20261204.xlsx) — Summary, segment sheets, recommendations, email draft, and Methodology sheet.
- [Data description](data/README.md) — source files, field meanings, and scope.
- [Methodology](docs/methodology.md) — calculation rules and assumptions.
- [Recommendations](docs/recommendations.md) — practical actions linked to observed segments.
- [Email draft](docs/email-draft.md) — summary for the retention team.

## Data source and scope

The analysis uses the supplied `Bank_Churn.csv` and `Bank_Churn_Data_Dictionary.csv`, interpreted using the provided DATA NOTES. The source data is described here; the individual-level CSV is not included in this repository.

## Main calculation

For the full dataset and each segment, churn rate is the number of churned customers divided by total customers in that group. A customer is counted as churned when `Exited` (or `Churn`) equals 1. See the workbook's Methodology sheet and the linked methodology note for definitions and assumptions.
