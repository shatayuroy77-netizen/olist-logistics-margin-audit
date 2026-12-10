# Day 2 · Seller Dispatch Delays

**In one line:** don't penalize 3,000 sellers; 12 sellers cause 43% of the late deliveries that sellers cause.

## 1. The question

**Camila Duarte, Head of Vendor Operations (simulated):** "Leadership wants a blanket penalty on all 3,000 sellers for late dispatch. Before we trigger a seller revolt: who is actually breaking our promises?"

So I had to answer: how often do sellers miss their deadline, does it reach the customer, and which sellers should be named?

## 2. What I did

1. Measured how often sellers handed items to the carrier after their deadline, Q1 vs Q2 (Step 1).
2. Put every Q2 item in one of four boxes: seller on time or late × customer on time or late (Step 2), and compared reviews in each box (Step 7).
3. Ranked sellers by the number of customers their delay made late, and checked their Q1 record (Steps 3 to 5).
4. Grouped sellers as chronic, reformed, got worse or exited, and compared their ratings (Steps 6, 8).
5. Checked impossible dates (Step 9) and built the final action list (Step 10).

## 3. What I found

1. **Seller delays were already falling.** 10.76% of items breached the deadline in Q1, 6.43% in Q2.
2. **Most seller delays never reach the customer.** In Q2, 1,236 of 1,456 late dispatches (85%) still arrived on time. Only 0.97% of items were late because of the seller. The carrier caused about 3 times more (675 items against 220).
3. **Customers punish a late arrival, not a late dispatch.** Late dispatch but on-time arrival: 4.12 stars, almost the same as a clean delivery (4.23). Late arrival: 2.29 to 2.61 stars.
4. **12 sellers cause 43% of the harm.** They caused 95 of the 220 seller-caused late deliveries. Only 7 of them also had a bad Q1, so a rule based on history would miss 5.

## 4. What the company should do

1. **Review the 12 sellers one by one,** then agree an action with each. Success = their late deliveries in Q3, against 95 in Q2.
2. **Don't penalize the 96 sellers with too little history;** check them again after Q3.
3. **Look at the carriers too:** they cause 3 times more late deliveries.

If the 12 fix their dispatch, seller-caused late deliveries fall from 220 to as few as 125 a quarter, with about 38 fewer 1-star reviews (95 × the gap between 48% and 8% one-star). Both are upper estimates.

## How I kept the numbers right

| Rule | Why |
|---|---|
| Counted per item | Each item has its own seller and its own deadline (`shipping_limit_date`). |
| Breach = handed to carrier after `shipping_limit_date` | The deadline has a time of day, so the full timestamp is compared. |
| Late = `DATE(delivered) > DATE(estimated)` | Same as Day 1. Using timestamps first gave 1.17% instead of 0.97%; the mismatch with Day 1 caught it. |
| Rank by late customers, not breaches | Seller `7c67e1` had the most breaches (66) but 9 late customers; `06a2c3` had 49 breaches and 27. |
| At least 20 items per seller; breach limit 10% | 10% is close to the Q1 average. At 15%, chronic sellers fall from 25 to 15, but their late customers only from 75 to 68. |
| "Exited" is its own group | 14 sellers almost stopped selling in Q2. They didn't improve; they left. |
| Impossible dates kept | 715 items (1.55%) were handed over before approval. Removing them moves the breach rate by 0.2 points at most. |

## Limits

- Reviews belong to orders but are counted per item, so big orders weigh more.
- High-breach sellers get lower ratings (3.94 against 4.19), but that is a link, not proof of cause.
- The 20-item, 10% and 3-customer limits are judgment calls.

## Files

- `02_merchant_dispatch_audit.sql`: all queries in order (Step 1 to Step 10)
- [`Day2_Seller_SLA_Deck.pdf`](./Day2_Seller_SLA_Deck.pdf): 13-slide deck
- `outputs/`: 10 result CSVs (d02_01 to d02_10)
