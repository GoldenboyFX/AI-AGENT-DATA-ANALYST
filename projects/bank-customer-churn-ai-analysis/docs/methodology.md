# Methodology

## Source inventory

| Source | Use in this project |
| --- | --- |
| `Bank_Churn.csv` | Customer records used for the calculations. |
| `Bank_Churn_Data_Dictionary.csv` | Field reference used to interpret columns. |
| DATA NOTES supplied with the task | Churn definition and requested segment breakdowns. |
| `Bank_Churn_Messy.xlsx` | Present in the source folder; not used to calculate the results. The analysis uses the CSV source. |
| `Bank_Customer_Churn_Analysis_Updated_20261204.xlsx` | Final analysis deliverable, including its Methodology sheet. |

## Definitions and calculations

- Total customers: number of customer records included in the analysis.
- Churned: records where `Exited` (or `Churn`) equals 1.
- Overall churn rate: total churned customers divided by total customers.
- Segment churn rate: churned customers in a segment divided by total customers in that segment.
- Percentages are presented as churn rates; customer counts are shown alongside them in the workbook.

The overall result is 2,037 churned customers out of 10,000, or 20.37%. Segment sheets use the same numerator and denominator logic within each group.

## Segment groupings

The workbook breaks results down by Geography, Gender, Age Groups, Tenure, NumOfProducts, IsActiveMember, and Balance Ranges. Age and Balance categories use the labels and ranges shown in the workbook. Tenure is expressed in years; product count and activity are taken from the corresponding source fields.

## Assumptions and scope

- The source row represents one customer for the count calculations.
- `Exited` and `Churn` have the same meaning when the source uses either name: 1 is churned and 0 is stayed.
- `IsActiveMember` 1 means active and 0 means inactive.
- Only the supplied CSV was used as the calculation source; the messy Excel source was not combined with it.
- This is a descriptive segment analysis. Segment differences are observations in the supplied data and do not establish cause.
- No external sources or additional data were used.
