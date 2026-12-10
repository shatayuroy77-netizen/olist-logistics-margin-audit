# Olist SQL Case Study: Five Claims, One Dataset

Five managers each made a claim about an online marketplace, and I tested each one with SQL on real data. Each claim was partly right, but each planned action pointed at the wrong place.

**Data:** the public [Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) Brazilian e-commerce dataset, about 100,000 orders in 9 tables, loaded into MySQL with Python.
**Period:** orders bought January to June 2018, split into Q1 and Q2. Repeat buying uses the full history (Sep 2016 to Aug 2018).
**Note:** the managers and their messages are made up. The data and every number are real.

## Five claims, five answers

| Day | The claim (who asked) | What I found | What I recommended |
|---|---|---|---|
| [1](Day-01-Delivery-Analysis/) | "Late deliveries are a crisis, and the carriers are to blame." (Head of Logistics) | Real in Q1 (12.88% late), already 4.17% in Q2. Late orders lose their time with the carrier. | Review carriers only in the 3 states still above 12% late. |
| [2](Day-02-Seller-SLA/) | "Penalize all 3,000 sellers for late dispatch." (Head of Vendor Operations) | Only 0.97% of items reached the customer late because of the seller. 12 sellers caused 43% of those. | Act on 12 named sellers, not 3,000. |
| [3](Day-03-Freight-Economics/) | "We are losing cash on interstate freight." (CFO) | Customers paid the freight in 99.76% of orders. Northeast buyers pay the most, with almost no local sellers. | Get carrier invoices, then recruit Northeast sellers. |
| [4](Day-04-Payment-Retention/) | "Slow Boleto and one-time buyers waste our acquisition money." (Head of Growth & FinTech) | Boleto waits 33 hours and 97% buy once, but Boleto and card buyers return at the same 2.99%. | Move part of the budget to repeat buying; ask for acquisition cost. |
| [5](Day-05-Category-Retention/) | "Spend R$ 2M on Electronics and Office Furniture, the high-ticket categories." (Head of Growth) | Electronics is low-ticket (R$ 50.88 vs R$ 119.25), and both categories' buyers return less than average. | Hold the R$ 2M; run a small test where buyers already return. |

Each day's README follows the same order: **the question → what I did → what I found → what the company should do**, then the rules, limits and files.

## Rules used on every day

- **Late** = delivered date after the promised date, comparing dates only. The promised date is stored at midnight, so comparing full timestamps would count same-day deliveries as late.
- **One row = one thing.** Seller and route questions count items, because each item has its own seller. Payment and review questions count orders.
- **Total first, then join.** `order_items`, `order_payments` and `order_reviews` have several rows per order. Each is reduced to one row per order before joining, or the join counts orders twice.
- **Customers** are counted by `customer_unique_id`. Olist gives a new `customer_id` to every order.
- **Fair comparisons.** Freight is compared per R$ 100 of goods, not as an average, because pricier items pay more freight. Overall averages are total ÷ total.
- **Minimum size.** Rankings need at least 20 items (sellers, routes) or 100 (categories), so a handful of orders cannot top a list.
- **No claims without a column.** The data has no carrier cost, margin or marketing spend, so no number here is a profit or a loss.

## How it was built

- **Loading:** `scripts/data_ingestion.py` reads the 9 CSV files with pandas and writes them to MySQL in batches of 10,000 rows. Date columns are converted to DATETIME in Step 0 of Day 1.
- **Indexes:** pandas stored the id columns as TEXT with no keys, so four-table joins ran out of memory. Day 3, Step 0 adds indexes on the join columns (Olist ids are 32 characters, so `order_id(32)`). Run it once before Days 3 to 5.
- **Views:** `v_one_review` (one review per order), `v_seller_quarters` (each seller's Q1 and Q2 totals) and `v_clean_delivered_items` (delivered items with English category names). They keep a rule in one place.
- **Temporary tables:** Days 4 and 5 find each customer's first order with `ROW_NUMBER()` in an indexed temporary table, so the query finishes in seconds.

**SQL used:** CASE WHEN, DATEDIFF, TIMESTAMPDIFF, CTEs, views, temporary tables, indexes, window functions (DENSE_RANK, ROW_NUMBER, SUM OVER, COUNT OVER), WITH ROLLUP.

## Folders

```
├── scripts/data_ingestion.py
├── Day-01-Delivery-Analysis/     SQL · deck · README · 11 result CSVs
├── Day-02-Seller-SLA/            SQL · deck · README · 10 result CSVs
├── Day-03-Freight-Economics/     SQL · deck · README · 8 result CSVs
├── Day-04-Payment-Retention/     SQL · deck · README · 6 result CSVs
└── Day-05-Category-Retention/    SQL · deck · README · 7 result CSVs
```

Shatayu Roy · [LinkedIn](https://www.linkedin.com/in/shatayu-roy/)
