# Interview walkthrough: explain this project in 2 minutes

## Honest framing
"I followed a Python-SQL churn tutorial, rebuilt it myself, and extended it with contract-type, CLTV and acquisition-source analysis. The dataset is a small practice set of 21 customers across 3 tables."

## 60-second story
1. **Problem:** find who churns and why for an OTT platform.
2. **Import:** connected Python to SQLite with `sqlite3`, loaded the 3 tables with `pd.read_sql`.
3. **Clean:** dropped empty columns, fixed dtypes (text -> datetime), standardised gender, fixed a typo, filled missing country from a state lookup, de-duplicated support.
4. **Merge:** left-joined on `customer_id`. Caught a bug: the support table had repeat complaints, so a naive join gave 23 rows instead of 21 (row inflation). Fixed by keeping the latest complaint and adding `complaint_count`.
5. **Features:** `churn_flag`, `tenure_days`, `age`, `churn_risk` (Low/Medium/High from churn score).
6. **KPIs (29):** churn 28.6%, retention, ARPU, MRR leakage, CLTV erosion, escalation rate, etc.
7. **Findings:** Monthly 55.6% vs Annual 8.3%; Basic plan 60%; Referral 83%; escalation correlates 0.77 with churn.
8. **Actions:** push annual plans, fix Basic/referral, faster escalation handling, target at-risk active customers.

## Likely questions and short answers
- **What is churn?** Customers who stop using/paying for the service. Here: a subscription with a cancellation date.
- **Churn vs retention rate?** Churned / total; retention = 1 - churn.
- **MRR / ARPU / CLTV?** Monthly recurring revenue; average revenue per user; total value a customer brings over their lifetime.
- **Why did you de-duplicate support?** One-to-many join inflates rows and corrupts every aggregate downstream.
- **Why left join?** Keep all subscribers even if they never complained.
- **`loc` vs `groupby`?** `loc` filters rows/columns; `groupby` aggregates per category.
- **What does correlation 0.77 mean? Does it prove causation?** Strong positive linear relationship; no, correlation is not causation.
- **Why ordered encoding?** `cat.codes` numbers alphabetically (High=0, Low=1); explicit order keeps Low < Medium < High meaningful.
- **Matplotlib vs Seaborn?** Seaborn is built on Matplotlib; shorter code for statistical plots like heatmaps.
- **Limitations?** Only 21 rows; percentages are unstable; currency unspecified; churn score was given, not modelled by me; no prediction/ML.
- **Next step?** Larger data, logistic regression/random forest for churn prediction, Power BI dashboard.

## CV wording that is fully backed by this project
- Built an end-to-end churn analytics pipeline for an OTT platform by integrating subscriber data across three relational tables using Python and SQLite (pandas, sqlite3).
- Computed 29 KPIs (churn 28.6%, retention, ARPU, MRR leakage, CLTV erosion, escalation rate) and found monthly-contract churn of 55.6% vs 8.3% for annual (6.7x).
- Cleaned and validated data (type fixes, standardisation, missing-value imputation, de-duplication that corrected a join inflating rows from 21 to 23); delivered charts and an executive summary.

Notes: write "73.94 MRR" and "2,047 CLTV" without a currency symbol unless you can justify it. Only claim skills you can demo live (SQL JOIN/GROUP BY, pandas groupby/merge).
