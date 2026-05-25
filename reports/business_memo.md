# Business Memo: Pre-Retention-Campaign Investigations

**To:** D2C Brand — Product, Marketing, Customer Success Leadership  
**From:** Analytics  
**Date:** 2026-05-25  
**Re:** Customer churn analysis — findings and recommended actions before any campaign launch

---

## TL;DR

- **~40–45% of our 2,400 tracked customers are at risk of churning in the next 60 days** — this is significantly above healthy D2C benchmarks and requires immediate, segmented action rather than a mass campaign.
- **Three signals reliably identify at-risk customers before they leave:** not placing an order in 90+ days, filing 3 or more support tickets, and going completely dark on web activity.
- **Nearly 58% of customers (≈1,386 people) have never been assigned a loyalty tier** — this is the single largest untapped retention lever and requires no new data.

---

## Top Risk Segments Identified

Ranked by estimated business impact (segment size × churn lift above baseline):

| Rank | Segment | Approx. Size | Key Signal |
|------|---------|-------------|------------|
| 1 | **Unassigned loyalty tier** | ~1,386 customers | No tier = no stickiness mechanism. These customers have the highest churn exposure and no reward to stay. |
| 2 | **Inactive 90+ days** (no recent order) | ~varies — see notebook | Churn rate materially above baseline. Inactivity is the single strongest predictor we found. |
| 3 | **Zero web sessions in last 30 days** | ~varies — see notebook | Digital disengagement precedes purchase drop-off. These customers are mentally gone before they formally churn. |
| 4 | **3+ support tickets** | Smaller, high-urgency | Each additional ticket significantly raises churn probability. These are your most frustrated customers. |
| 5 | **High return rate (>50% of orders returned)** | Small but vocal | Persistent returns signal a product-fit problem, not a pricing problem. Discounts will not retain them. |

---

## What To Investigate BEFORE Launching Any Retention Campaign

1. **Confirm the campaign cost anomaly in the data** — a number of customers show a non-zero campaign cost despite having received no campaign (`last_campaign_received = 'none'`). If this is a pipeline bug, our campaign ROI calculations are inflated. If it reflects a real overhead cost, it needs to be accounted for in budget planning.

2. **Clarify what "manual_priority_bucket" represents** — this column labels customers as high/medium/low priority and is almost certainly derived from prior churn risk scoring. Using it to select retention targets would mean we are only acting on customers someone already flagged — and missing the rest. We need to know who assigned this and when.

3. **Investigate customers with zero orders** — a subset of our 2,400 customers have never placed an order. Sending them a discount voucher to "come back" makes no sense if they never bought in the first place. Segment them out of retention flows immediately.

4. **Audit the loyalty tier assignment process** — 58% of customers have no tier. Is this because the programme is new, because the threshold is too high, or because tier assignment is not automated? If new customers are never proactively enrolled, we are forfeiting our most powerful retention tool for the majority of the base.

5. **Validate the 90-day inactivity signal with the CS team** — before automating win-back emails at the 90-day mark, confirm whether any of these customers are seasonal buyers (e.g., skincare routines change with seasons) or B2B stockers. Misclassifying them will waste campaign spend and annoy good customers.

6. **Check whether return-heavy customers have already been refunded and are still active** — a high return rate combined with continued purchases may indicate a gaming behaviour (buy-return-rebuy on promotions). These customers need a different intervention than genuine dissatisfied buyers.

---

## Recommended Next Steps

1. **Immediately enrol all "Unassigned" loyalty customers into a lightweight onboarding journey** — even a points-earning entry tier costs nothing to create and materially increases switching costs. Target: all ~1,386 unassigned customers within 2 weeks.

2. **Build a 3-trigger alert in CRM:** customer has (a) not ordered in 60 days, OR (b) opened no emails in 30 days, OR (c) filed a second support ticket in 60 days → auto-enrol in retention cohort for review. These are the leading indicators identified in the data. Do not wait for the full 90 days.

3. **Commission a root-cause investigation into the top-returning product categories** — the return-rate signal indicates a product-fit problem that discounts cannot solve. Fixing the underlying listing quality, product descriptions, or shade-matching tools will reduce churn and returns simultaneously.

---

*Full analysis with supporting charts and data quality documentation is available in the Part 1 EDA notebook (`notebooks/eda_audit.ipynb`) and `reports/data_quality_report.md`.*
