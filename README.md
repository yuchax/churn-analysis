# Churn Analysis & Customer Intelligence: OTT Platform

End-to-end churn analytics on a streaming platform's subscriber data: SQLite -> pandas cleaning -> merge -> feature engineering -> 29 KPIs -> charts -> insights.

**Stack:** Python, SQL (SQLite3), pandas, NumPy, Matplotlib, Seaborn, Jupyter.

> Dataset: 3 relational tables, **21 customers** (small practice dataset). Results are illustrative, not statistically conclusive.
> Learned by following the Rishabh Mishra "Churn Analysis" Python/SQL tutorial (YouTube), then extended with contract-type, CLTV and acquisition-source analysis.

## Structure
```
data/customer_churn.db        source database (db_customer, db_subscription, db_support)
notebooks/churn_analysis.ipynb  full analysis (run top to bottom)
outputs/                      charts (PNG), kpi_summary.csv, exported_churn_data.csv, retention_targets.csv
reports/executive_summary.md  one-page findings and actions
reports/interview_walkthrough.md  walkthrough of the project for interviews
```

## Run it
```bash
git clone https://github.com/yuchax/churn-analysis.git
cd churn-analysis/notebooks
pip install pandas numpy matplotlib seaborn notebook
jupyter notebook churn_analysis.ipynb
```

## Key results
| Metric | Value |
|---|---|
| Churn rate | 28.57% (6 of 21) |
| Monthly vs Annual contract churn | 55.6% vs 8.3% (6.7x) |
| Churn by plan | Basic 60%, Standard 22%, Premium 14% |
| MRR leakage (churned customers) | 73.94 (18.7% of MRR; currency not specified) |
| CLTV erosion | 2,047 (11.8% of total CLTV) |
| Escalation rate / correlation with churn | 19% / 0.77 |

## Data quality fixes (shown in the notebook)
Dropped empty columns, converted text dates to datetime, standardised gender and a typo, filled missing countries via a state lookup, and de-duplicated the support table (a naive join inflated 21 rows to 23).
