# Tata Play Subscriber Retention & Support Copilot

## Overview

This project builds one internal tool for a (fictional) Tata Play data and AI team. It has four connected Parts:

- **Part A:** clean the messy subscriber and recharge exports and store them in a SQLite database.
- **Part B:** predict which subscribers will cancel in April 2026.
- **Part C:** group subscribers into segments, predict next-cycle revenue and rank revenue at risk.
- **Part D:** language-model tools for ticket classification, policy answers and retention briefs.

All data is synthetic (made by `generate_data.py`). All money is in Indian Rupees (INR). The observation window ends on 2026-03-31 and the churn label covers April 2026. Every language-model call goes through the offline `mock_llm.py`.

## Reproduce

Run these commands in order from the repository root (Python 3.11 or 3.12).

1. `python -m venv venv`
2. `source venv/bin/activate` (Windows: `venv\Scripts\activate`)
3. `pip install -r requirements.txt`
4. `python generate_data.py`
5. `python part_a.py`
6. (Part B to D scripts will be added here as they are written.)

The last line printed by step 4 is:
`generated: subscribers=2415 recharges_raw=13055 tickets=150 policy_files=5`

## Part A: Data Foundation

### Setup

A virtual environment was created and the allowed libraries were installed. `requirements.txt` was made with `pip freeze`. `.gitignore` lists `.env`, `venv/` and `__pycache__/`. `generate_data.py` and `mock_llm.py` are used unmodified. No missing value was filled in this Part.

### Audit of the raw tables

**subscribers.csv (raw): shape (2415, 17)**

| Column | Type | Missing | Missing % |
|---|---|---|---|
| subscriber_id | text | 0 | 0.00 |
| city | text | 0 | 0.00 |
| plan_id | text | 0 | 0.00 |
| tenure_months | integer | 0 | 0.00 |
| age | float | 99 | 4.10 |
| payment_mode | text | 116 | 4.80 |
| auto_renew | text | 0 | 0.00 |
| add_on_count | integer | 0 | 0.00 |
| monthly_recharge_inr | integer | 0 | 0.00 |
| hours_watched_per_week | float | 0 | 0.00 |
| hd_hours_per_week | float | 0 | 0.00 |
| sports_hours_per_week | float | 0 | 0.00 |
| channels_watched | integer | 0 | 0.00 |
| support_calls_90d | integer | 0 | 0.00 |
| closure_request_logged | text | 0 | 0.00 |
| next_cycle_recharge_inr | float | 516 | 21.37 |
| churned | integer | 0 | 0.00 |

Other findings: 15 exact duplicate rows (2,400 distinct IDs), 6 ages outside 10 to 100, 22 city spellings, 6 auto-renew spellings.

**recharges.csv (raw): shape (13055, 6)**

| Column | Type | Missing | Missing % |
|---|---|---|---|
| recharge_id | text | 0 | 0.00 |
| subscriber_id | text | 0 | 0.00 |
| recharge_date | text | 0 | 0.00 |
| amount_inr | text | 0 | 0.00 |
| status | text | 0 | 0.00 |
| channel | text | 0 | 0.00 |

Other findings: 60 exact duplicate rows (12,995 distinct IDs), 366 amounts that are not plain numbers (text such as "INR 499"), 6 status spellings, 10 rows whose subscriber does not exist.

### Cleaning rules

**Subscribers (2,415 rows to 2,400 rows)**

| Rule | Count |
|---|---|
| Remove exact duplicate rows | 15 removed |
| City: trim spaces, fix case, map old names (Bangalore to Bengaluru, Bombay to Mumbai, Madras to Chennai, Calcutta to Kolkata, New Delhi to Delhi, Hyd to Hyderabad) | 22 spellings reduced to 7 cities |
| Auto-renew: Y/yes/Yes to Yes, N/no/No to No | 6 spellings reduced to 2 |
| Age outside 10 to 100 set to missing (not filled) | 6 values |

Result: Mumbai 524, Delhi 436, Chennai 391, Bengaluru 386, Hyderabad 262, Pune 245, Kolkata 156. Auto-renew No 1,355 and Yes 1,045. 514 of 2,400 subscribers churned (21.42%).

**Recharges (13,055 rows to 12,985 rows)**

| Rule | Count |
|---|---|
| Remove exact duplicate rows | 60 removed |
| Remove rows whose subscriber_id is not in subscribers | 10 removed |
| Status converted to lower case | 6 spellings reduced to 3 (success, failed, pending) |
| Text amounts rebuilt from the subscriber's monthly_recharge_inr | 364 rebuilt |
| recharge_date parsed to a date | all rows |

Result: success 11,442, failed 1,422, pending 121. Total successful recharge amount: INR 6,457,573. The 366 text amounts in the raw file became 364 after duplicates and unknown subscribers were removed.

### Database and SQL queries

The three clean tables (`subscribers`, `recharges`, `plans`) are saved in `data/tataplay.db`. The four queries are in `sql/queries.sql` and are run from Python in `part_a.py`. Only successful recharges are used.

**Q1: Revenue by plan** (join recharges, subscribers and plans)

| Plan | Total revenue (INR) | Average recharge (INR) | Distinct subscribers |
|---|---|---|---|
| Premium | 1,471,199 | 860.35 | 339 |
| Standard | 1,323,622 | 492.60 | 559 |
| Standard HD | 1,283,471 | 645.61 | 407 |
| Premium Plus | 1,262,398 | 1,075.30 | 228 |
| Basic | 782,554 | 326.61 | 493 |
| Basic Lite | 334,329 | 224.83 | 298 |

A pandas check of the Premium row gives the same sum (1,471,199), mean (860.35) and 339 distinct subscribers.

**Q2: Subscribers who never recharged** (LEFT JOIN, recharge key IS NULL)

76 subscribers have no successful recharge, and 68 of them have tenure 0 (new subscribers). An INNER JOIN keeps only subscribers that have a matching row in recharges, so these 76 would disappear from the result and nobody would see them. A LEFT JOIN keeps every subscriber, and the rows with a NULL recharge key are exactly the ones with no successful recharge.

**Q3: Ranking within a city** (RANK, DENSE_RANK and ROW_NUMBER side by side, ROW_NUMBER ties broken by subscriber_id)

Number of subscribers with RANK = 1 per city:

| City | Rank-1 count |
|---|---|
| Bengaluru | 10 |
| Chennai | 10 |
| Delhi | 5 |
| Hyderabad | 5 |
| Kolkata | 2 |
| Mumbai | 6 |
| Pune | 4 |

Many subscribers tie on the same total, so RANK and DENSE_RANK give them all rank 1, while ROW_NUMBER gives each one a different number (decided by subscriber_id).

**Q4: Running total for TP00010** (successful recharges, ordered by date and ID)

| Recharge ID | Date | Amount (INR) | Running total (INR) |
|---|---|---|---|
| R000053 | 2025-10-15 | 498 | 498 |
| R000055 | 2025-12-15 | 498 | 996 |
| R000056 | 2026-01-15 | 498 | 1,494 |
| R000057 | 2026-02-15 | 498 | 1,992 |
| R000058 | 2026-03-13 | 498 | 2,490 |

5 rows, ending at 2,490.

## Part B: Churn Prediction

To do.

## Part C: Segments and Revenue

To do.

## Part D: Support Copilot

To do.

## Limitations and Next Steps

To do. (At least four honest limitations are needed, for example: synthetic data, one time window, a deterministic mock language model, and a priority list built from test subscribers whose outcome is already known.)
