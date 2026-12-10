# Day 1 · Late Deliveries

**In one line:** late deliveries were a real problem in Q1 2018, but they were already falling, and the delay sits with the carrier, not the seller.

## 1. The question

**Marcos Silva, Head of Logistics (simulated):** "Review scores are falling, delay complaints are at a record high, and Commercial blames the carriers. I need numbers I can defend at the board."

So I had to answer: is the delivery crisis real, is it getting worse, and is it the carriers' fault?

## 2. What I did

1. Measured the share of late orders in Q1 and Q2 2018, and compared promised vs actual delivery days (Steps 1a, 1b).
2. Split each order's time into **seller days** (approved → handed to carrier) and **carrier days** (handed to carrier → delivered), for late and on-time orders (Steps 2a, 2b).
3. Compared review scores for late and on-time orders, overall and by state (Steps 3, 4).
4. Checked that cancelled orders and review timing don't change the picture (Steps 5a, 5b, 6).
5. Put the monthly 1-star rate next to the monthly late rate (Steps 7, 8).

## 3. What I found

1. **The crisis was real, but easing.** 12.88% of Q1 orders arrived late; in Q2, 4.17%.
2. **Delivery really got faster.** The promise stayed about 25 days, while actual delivery fell from 15.67 to 10.69 days.
3. **A late order costs about 2 stars.** Q1: late 2.01, on time 4.22.
4. **The time is lost with the carrier.** Late orders spent 30.80 days with the carrier, on-time orders 9.50. The seller added only 1.55 extra days.
5. **Three states still lag.** Bahia (14.88%), Pará (14.38%) and Ceará (12.92%) were still above 12% late in Q2.

## 4. What the company should do

1. **Don't change all carrier contracts.** The late rate already fell to 4.17%.
2. **Review carriers in Bahia, Pará and Ceará.** Success = their late rate moving toward 4.17%.
3. **Track the monthly late rate next to review scores.** Both peaked in March and April (17.07% late, 19.54% one-star) and were back down by May.

## How I kept the numbers right

| Rule | Why |
|---|---|
| Late = `DATE(delivered) > DATE(estimated)` | The promised date is stored at midnight. Full timestamps would have shown 14.58% late in Q1, not 12.88%. |
| One review per order (view `v_one_review`) | 99,224 review rows cover only 98,673 orders. |
| 321 orders left out of seller and carrier days | They were handed to the carrier before they were approved, which is impossible. |
| Quarters by purchase date, delivered orders only | Same base for every rate. Cancelled orders lower the score by only 0.06 stars. |

## Limits

- No carrier names: this shows the carrier leg is slow, not which carrier.
- Distance is not measured and may explain part of the carrier gap.
- "Easing" rests on one quarter of improvement.

## Files

- `01_delivery_crisis_investigation.sql`: all queries in order (Step 0 to Step 8)
- [`Day1_Delivery_Audit_Deck.pdf`](./Day1_Delivery_Audit_Deck.pdf): 13-slide deck
- `outputs/`: 11 result CSVs, one per step
