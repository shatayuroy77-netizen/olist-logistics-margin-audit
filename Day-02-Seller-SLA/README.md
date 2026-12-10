# Day 2 · Seller Dispatch Delays

**In one line:** don't penalize 3,000 sellers; 12 sellers cause 43% of the late deliveries that sellers cause.

## 1. The question

**Camila Duarte, Head of Vendor Operations (simulated):** "Leadership wants a blanket penalty on all 3,000 sellers for late dispatch. Before we trigger a seller revolt: who is actually breaking our promises?"

## 2. What I did

1. Measured late dispatch (handed to carrier after the seller's deadline), Q1 vs Q2 (Step 1).
2. Put every Q2 item in one of four boxes, seller on time or late × customer on time or late, and compared stars in each (Steps 2, 7).
3. Ranked sellers by how many customers their delay made late, and grouped them by Q1 vs Q2 record (Steps 3 to 6, 8).
4. Checked impossible dates and built the final list (Steps 9, 10).

## 3. What I found

1. **Seller delays were already falling.** Late dispatch: 10.76% of items in Q1, 6.43% in Q2.
2. **Most late dispatches still arrive on time.** In Q2, 1,236 of 1,456 (85%) did. Only 0.97% of items were late because of the seller; the carrier caused about 3 times more (675 vs 220).
3. **Customers punish late arrival, not late dispatch.** Late dispatch but on-time arrival: 4.12 stars, close to a clean delivery (4.23). Late arrival: 2.29 to 2.61.
4. **12 sellers cause 43% of the harm** (95 of 220). Only 7 had a bad Q1 too, so a rule based on history would miss 5.

## 4. What the company should do

No blanket penalty. Review the 12 named sellers one by one, and judge it by their late deliveries in Q3 against 95 in Q2.

## How I kept the numbers right

| Rule | Why |
|---|---|
| Counted per item | Each item has its own seller and deadline. |
| Late = `DATE(delivered) > DATE(estimated)` | Same as Day 1, so the numbers agree. |
| Rank by late customers, not breaches | Seller `7c67e1` had the most breaches (66) but 9 late customers. |
| At least 20 items; breach limit 10% | At 15%, chronic sellers fall from 25 to 15, but their late customers only from 75 to 68. |

## Limits

- Reviews belong to orders but are counted per item, so big orders weigh more.
- High-breach sellers get lower ratings (3.94 vs 4.19): a link, not proof of cause.

## Files

- `02_merchant_dispatch_audit.sql`: all queries (Step 1 to Step 10)
- [`Day2_Seller_SLA_Deck.pdf`](./Day2_Seller_SLA_Deck.pdf): deck
- `outputs/`: 10 result CSVs (d02_01 to d02_10)
