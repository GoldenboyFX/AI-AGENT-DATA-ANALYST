# Data description

## Supplied sources

- `Bank_Churn.csv` — source rows analyzed for the churn workbook (10,000 customers).
- `Bank_Churn_Data_Dictionary.csv` — supporting field descriptions.
- DATA NOTES supplied with the task — definitions and segment requirements.
- `Bank_Churn_Messy.xlsx` — present in the source folder but not used to calculate workbook results; the analysis used the CSV source.

The workbook created for this analysis is in [`outputs/`](../outputs/). Individual-level source rows are not included in this public repository.

## Fields used or described

| Field | Meaning used in the analysis |
| --- | --- |
| `Exited` or `Churn` | 1 means the customer left; 0 means the customer stayed. |
| `Geography` | Country or region. |
| `Gender` | Customer gender as recorded in the source. |
| `Age` | Customer age; grouped in the workbook for segment reporting. |
| `Tenure` | Years with the bank. |
| `Balance` | Customer account balance; grouped into workbook ranges. |
| `NumOfProducts` | Number of bank products held. |
| `HasCrCard` | Credit card indicator. |
| `IsActiveMember` | 1 means active; 0 means inactive. |
| `EstimatedSalary` | Estimated salary in the source. |
| `CreditScore` | Customer credit score in the source. |

## Analysis scope

The workbook reports overall churn and segment counts and rates for Geography, Gender, Age groups, Tenure, Number of products, Active member status, and Balance ranges. Credit card status, Estimated Salary, and Credit Score are documented source fields but are not among the requested segment breakdowns.
