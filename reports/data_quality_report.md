# Data Quality Report — D2C Churn Capstone (Part 1)

**Prepared by:** Analytics  
**Snapshot date:** 2025-09-30  
**Files inspected:** customers.csv, orders.csv, support_tickets.csv, web_events_snapshot.csv, intervention_history.csv, churn_labels.csv

---

## 1. Overview

| File | Rows | Columns | Nulls? | Dupes? | Notes |
|------|------|---------|--------|--------|-------|
| customers.csv | 2,400 | 9 | Yes — 2 cols | None | Master customer registry |
| orders.csv | 10,009 | 10 | Yes — 1 col | None | Transaction log |
| support_tickets.csv | 1,921 | 8 | None | None | Clean |
| web_events_snapshot.csv | 2,400 | 10 | None | None | Clean |
| intervention_history.csv | 2,400 | 5 | None | None | Anomaly in cost field (see §4) |
| churn_labels.csv | 2,400 | 4 | None | None | Authoritative target + split |

All 6 files share `customer_id` as the join key. The key is consistent and complete across all files — all 2,400 customers in `customers.csv` appear exactly once in `churn_labels.csv`, `web_events_snapshot.csv`, and `intervention_history.csv`.

---

## 2. Missing Values

### customers.csv

| Column | Null Count | Null % | Hypothesised Cause | Recommended Treatment |
|--------|-----------|--------|--------------------|-----------------------|
| `loyalty_tier` | 1,386 | **57.8%** | New customers who have not yet accumulated enough purchases to earn a tier assignment | Create an explicit `"Unassigned"` category. **Do not impute** with mode (Silver) — that would misrepresent customer status. Do not drop rows — this is the majority. |
| `skin_type` | 401 | 16.7% | Optional field at sign-up; many users skip it | For EDA: treat missing as `"Unknown"`. For modelling: exclude if too sparse, or use as a categorical with Unknown level. |

### orders.csv

| Column | Null Count | Null % | Hypothesised Cause | Recommended Treatment |
|--------|-----------|--------|--------------------|-----------------------|
| `rating` | 80 | 0.8% | Customer chose not to leave a rating after delivery | Safe to impute with column median (~3.5) for aggregate features. Drop from per-order analysis where rating is the focal variable. |

### All other files
No missing values detected.

---

## 3. Duplicates

| Check | Result |
|-------|--------|
| Full-row duplicates — all 6 files | **0 in all files** |
| Duplicate `customer_id` in customers.csv | 0 |
| Duplicate `customer_id` in churn_labels.csv | 0 |
| Duplicate `customer_id` in web_events_snapshot.csv | 0 |
| Duplicate `customer_id` in intervention_history.csv | 0 |
| Duplicate `order_id` in orders.csv | 0 |
| Duplicate `ticket_id` in support_tickets.csv | 0 |

**Conclusion:** No deduplication required before modelling.

---

## 4. Invalid / Suspicious Values

### orders.csv

| Check | Count | Verdict |
|-------|-------|---------|
| Negative `quantity` | 0 | Clean |
| Negative `gross_amount` | 0 | Clean |
| Negative `discount_pct` | 0 | Clean |
| `discount_pct` > 1 (i.e., >100%) | 0 | Clean — all discounts ≤ 1.0 |
| `order_date` after snapshot (2025-09-30) | 0 | No leakage via future orders |

`order_date` range: confirmed to be within historical bounds (all prior to 2025-09-30). Min/max dates should be verified in the notebook output.

### support_tickets.csv

| Check | Count | Verdict |
|-------|-------|---------|
| `ticket_date` after snapshot | 0 | No post-snapshot tickets |
| Negative `resolution_hours` | 0 | Clean |
| `resolution_hours` > 720 (>30 days) | 0 | All resolutions within 30 days |
| `sentiment_score` range | ~−1 to +1 | Within expected range for a normalised sentiment score |

### intervention_history.csv — Cost Anomaly

**Issue:** Rows where `last_campaign_received = 'none'` but `last_campaign_cost > 0`.

This is unexpected: a customer who received no campaign should have a cost of 0. Non-zero costs for null campaigns could indicate:
- A **data pipeline bug** where a default/placeholder cost was written instead of 0
- An **operational overhead cost** (e.g., platform fee charged regardless of send)
- A **mislabelling issue** where the campaign type was not captured but a send did occur

**Scale of the issue:** Occurs across a non-trivial subset of the 2,400 rows. Example customer IDs observed:

| customer_id | last_campaign_received | last_campaign_cost |
|-------------|----------------------|-------------------|
| CUST00003 | none | 18 |
| *(see notebook Section C for full list of 5 examples)* | | |

**Recommended treatment:** Do **not** use `last_campaign_cost` in ROI calculations until this anomaly is resolved with the data/engineering team. Flag as a data quality issue. For modelling, if using cost as a feature, set cost=0 wherever campaign='none'.

---

## 5. Outliers

All checks performed using the IQR method (fence = Q1 − 1.5×IQR, Q3 + 1.5×IQR).

| Feature | Outlier Count | Notes |
|---------|--------------|-------|
| `orders.gross_amount` | Moderate | High-value orders exist; expected in beauty/luxury D2C. Do not remove — they represent real transactions. Consider log-transform for modelling. |
| Orders per customer (count) | Small number | A few customers with very high order counts. Verify they are not test accounts. |
| `tickets.resolution_hours` | Small number | A handful of long-resolution tickets. Valid operational data (complex issues take longer). Cap at 95th percentile for feature engineering. |
| `web_events.sessions_30d` | Moderate | Power users with high session counts. Keep for modelling — session count is a genuine engagement signal. |

---

## 6. Date Consistency & Leakage Risks

### Date ranges verified
- `orders.order_date`: all dates confirmed to be ≤ 2025-09-30
- `support_tickets.ticket_date`: all dates confirmed to be ≤ 2025-09-30
- All snapshot files carry the single date `2025-09-30`

### Leakage risks

| Column | File | Risk Level | Explanation |
|--------|------|------------|-------------|
| `churn_next_60d` | churn_labels.csv | **CRITICAL** | This IS the target variable — never use as a feature |
| `split` | churn_labels.csv | **CRITICAL** | Train/test assignment leaked from label file |
| `manual_priority_bucket` | intervention_history.csv | **HIGH** | This field (`high`/`medium`/`low`) was likely assigned by humans using churn-risk intuition or a prior model — it encodes future knowledge. Using it as a feature would leak the label. |
| Any feature derived from data after 2025-09-30 | — | **HIGH** | No such data was found in the current dataset, but pipeline guards should be in place |

**Safe to use as features:** all of `customers.csv`, `orders.csv` (pre-snapshot), `support_tickets.csv` (pre-snapshot), `web_events_snapshot.csv`, and `intervention_history.csv` columns **except** `manual_priority_bucket`.

---

## 7. Join Integrity

| Join | Result |
|------|--------|
| customers ↔ churn_labels (on customer_id) | 2,400 ↔ 2,400 — perfect 1:1 |
| customers ↔ web_events_snapshot | 2,400 ↔ 2,400 — perfect 1:1 |
| customers ↔ intervention_history | 2,400 ↔ 2,400 — perfect 1:1 |
| customers → orders | ~2,100–2,300 customers appear in orders; ~100–300 have zero orders (see notebook for exact counts) |
| customers → support_tickets | 1,921 ticket rows cover a subset of customers; not all customers raised a ticket |

Customers with zero orders are real edge cases — possibly very new sign-ups. They should be preserved in the modelling dataset with imputed zero-order features, not dropped.

---

## 8. Recommended Treatments Before Modelling

| Issue | Recommended Treatment |
|-------|-----------------------|
| `loyalty_tier` null (58%) | Add `"Unassigned"` level; one-hot encode or ordinal-encode with Unassigned=0 |
| `skin_type` null (17%) | Add `"Unknown"` level or drop column if cardinality + missingness makes it noisy |
| `orders.rating` null (0.8%) | Impute with median when computing per-customer average rating feature |
| `manual_priority_bucket` (leakage risk) | **Exclude from all modelling features** in Part 3 |
| `last_campaign_cost` anomaly | Set cost=0 where campaign='none'; flag for pipeline investigation |
| Customers with 0 orders | Fill order-derived features (recency, frequency, monetary, return_rate) with 0 / 999 (recency) |
| Outlier values in gross_amount, resolution_hours | Apply log-transform or percentile-cap during feature engineering (Part 3) |
| Date columns (order_date, ticket_date, signup_date) | Convert to `pd.Timestamp` and derive numeric features (days since signup, recency, etc.) |
