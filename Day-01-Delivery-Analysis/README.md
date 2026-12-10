# Day 1 · Late Deliveries

**In one line:** late deliveries were a real problem in Q1 2018, but already falling, and the delay sits with the carrier, not the seller.

## 1. The question

**Marcos Silva, Head of Logistics (simulated):** "Review scores are falling, delay complaints are at a record high, and Commercial blames the carriers. I need numbers I can defend at the board."

Is the crisis real, is it getting worse, and is it the carriers' fault?

## 2. What I did

1. Measured late orders and promised vs actual delivery days, Q1 vs Q2 (Steps 1a, 1b).
2. Split each order's time into **seller days** (approved → handed to carrier) and **carrier days** (handed to carrier → delivered) (Steps 2a, 2b).
3. Compared review stars for late and on-time orders, overall, by state and by month (Steps 3, 4, 7, 8).
4. Checked that cancelled orders and review timing don't change the picture (Steps 5a, 5b, 6).

## 3. What I found

1. **Real, but easing.** Late orders fell from 12.88% (Q1) to 4.17% (Q2). The promise stayed about 25 days, while actual delivery fell from 15.67 to 10.69 days.
2. **A late order costs about 2 stars.** Q1: 2.01 late, 4.22 on time.
3. **The time is lost with the carrier.** Late orders: 30.80 carrier days, on-time: 9.50. The seller added only 1.55 extra days.
4. **Three states still lag.** Bahia (14.88%), Pará (14.38%) and Ceará (12.92%) were still above 12% late in Q2.

## 4. What the company should do

Don't change every carrier contract; review carriers only in Bahia, Pará and Ceará, and watch their late rate fall toward 4.17%.

## How I kept the numbers right

| Rule | Why |
|---|---|
| Late = `DATE(delivered) > DATE(estimated)` | The promised date is stored at midnight; timestamps would mark same-day deliveries late. |
| One review per order (`v_one_review`) | Some orders have two review rows. |
| 321 orders left out of seller and carrier days | Handed to the carrier before approval, which is impossible. |
| Quarters by purchase date, delivered orders only | Same base for every rate. |

## Limits

- No carrier names or distance: the carrier leg is slow, but not which carrier or why.
- "Easing" rests on one quarter.

## Files

- `01_delivery_crisis_investigation.sql`: all queries (Step 0 to Step 8)
- [`Day1_Delivery_Audit_Deck.pdf`](./Day1_Delivery_Audit_Deck.pdf): deck
- `outputs/`: 11 result CSVs
