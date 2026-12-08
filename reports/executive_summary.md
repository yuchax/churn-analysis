# Executive Summary: Subscriber Churn (OTT Platform)

**Scope:** 21 subscribers, 3 tables (customer, subscription, support). Small sample, so treat as directional.

## Headline
28.6% of subscribers (6 of 21) have churned. Churned customers account for 73.94 of monthly recurring revenue (18.7%) and 2,047 of lifetime value (11.8%). Currency is not specified in the data.

## What drives churn
| Driver | Finding |
|---|---|
| Contract type | Monthly 55.6% vs Annual 8.3% (6.7x) |
| Plan | Basic 60%, Standard 22%, Premium 14% |
| Acquisition source | Referral 83% (5 of 6), Paid 17%, Organic 0% |
| Support | 19% escalation rate; escalation vs churn correlation 0.77 |
| Geography | Karnataka 2 of 2 and Meghalaya 2 of 3 customers churned |
| Reasons | Switched to competitor (2); too expensive, content, streaming quality, forgot trial (1 each) |
| Risk score | All 6 churned customers had churn score 70+ |

## Recommended actions
1. Convert Monthly subscribers to Annual with a discount.
2. Review Basic plan pricing/content and referral offer quality.
3. Speed up resolution of escalated and repeat complaints.
4. Contact the active at-risk customers in `outputs/retention_targets.csv` (Premium first, then highest CLTV).
5. Re-run this analysis on the full customer base before acting on percentages.
