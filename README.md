# Customer Churn Analysis

A data analysis project that studies why customers leave and what a business can do to keep them.

## Problem Statement
28.4% of customers have churned. The goal is to find who is leaving, understand why, and act early.

## Dataset
Customer records with 22 columns, including region, segment, orders, complaints, satisfaction score, days since last purchase and churn status. There are 10,000 rows before cleaning and 9,900 after.

## Analysis Stages
1. **Data cleaning:** removed duplicates and standardised inconsistent values
2. **Descriptive:** customers by region, segment and favourite category
3. **Diagnostic:** churn by complaints, satisfaction and days inactive
4. **Predictive:** logistic regression (75% training, 25% testing)
5. **Prescriptive:** actions to retain at-risk customers

## Key Findings
- Churn is higher with more complaints, lower satisfaction and longer inactivity
- The model scored an AUC of 0.79 on test data
- Actual churn was 57% in the high-risk group and 10% in the low-risk group

## Recommendations
- Win back inactive customers with personal offers
- Resolve complaints quickly
- Follow up with customers who give low satisfaction scores

## Limitations
- The findings show associations, not proven causes
- Most date values are missing after conversion, so dates were not used
- The recommendations have not been tested yet

## Tools
Python, pandas, scikit-learn, PowerPoint

## Files
| File | Description |
|---|---|
| `Untitled0.ipynb` | Data cleaning notebook |
| `Customer_Churn_Analysis.pptx` | Final presentation |

The notebook covers data cleaning only. The model and additional label fixes used in the presentation are not included in it.
