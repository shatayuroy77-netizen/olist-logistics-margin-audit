# Day 4 · Payment Speed & Repeat Customers

**In one line:** Boleto is slow and 97% of customers buy only once, but Boleto is not why they don't come back.

## 1. The question

**Lucas Rocha, Head of Growth & FinTech (simulated):** "Marketing wants another R$ 2M to win new customers. But Boleto orders take over a day to approve, and almost nobody buys from us twice. Are we pouring money into a leaky bucket?"

*Boleto is a Brazilian bank slip; the order is approved only after the customer pays it.*

So I had to answer: is Boleto really slow, does it lose orders, do customers come back, and is Boleto the reason they don't?

## 2. What I did

1. Measured each payment method's share of orders and money (Step 1).
2. Measured approval time and lost orders for each method (Steps 2, 3).
3. Counted customers who bought once, twice and 3+ times, and the money from each group (Steps 4, 5).
4. Found each customer's first order with `ROW_NUMBER`, and compared the repeat rate by how they paid for it (Step 6).

## 3. What I found

1. **Boleto is slow.** In H1 2018 a Boleto order waited 33.15 hours for approval, and 57.13% waited over a day. Credit card: 4.65 hours and 7.04%. Boleto is 17.05% of the money paid.
2. **But it doesn't lose more orders.** Lost orders: Boleto 0.66%, credit card 0.77%.
3. **The bucket does leak.** 97.00% of customers bought once, and they bring 94.40% of the money. A two-order customer pays R$ 291.03 in total; a one-time buyer R$ 160.76.
4. **Boleto is not the leak.** First-time Boleto buyers came back at 2.99%, exactly like credit card buyers.

## 4. What the company should do

1. **Don't put all of the R$ 2M into new customers.** Move part of it to getting first-time buyers to order again. Success = the repeat rate, about 3% today.
2. **Don't sell faster Boleto as a retention fix.** Repeat buying is the same either way.
3. **Ask Marketing what one new customer costs.** A one-time buyer pays R$ 160.76 including freight, and that is revenue, not profit.

## How I kept the numbers right

| Rule | Why |
|---|---|
| Steps 1-3: Jan-Jun 2018, per order. Steps 4-6: full history, per customer | Six months is too short to see who comes back. |
| Customers by `customer_unique_id` | `customer_id` is new for every order. |
| One row per order and payment type before joining | Counting payment rows gave R$ 65.70 per voucher order; per order it is R$ 98.19. |
| Lost = cancelled or unavailable | The first version also counted orders still being shipped. |
| First payment = method with the most money in the first order | Some orders mix card and voucher. |
| Indexes and two indexed temporary tables | Step 6 never finished without them; now it runs in seconds. |

One delivered order has no payment row, so Step 5 has one buyer fewer than Step 4 (90,556 vs 90,557).

## Limits

- No acquisition cost in the data, so "wasted money" can't be measured.
- Unpaid Boletos are probably not in the data at all.
- Recent buyers had less time to come back; this affects every method alike.
- Step 6 shows Boleto doesn't explain repeat buying, not why customers leave.

## Files

- `04_payments_retention_audit.sql`: all queries in order (Step 1 to Step 6)
- [`Day4_Payment_Retention_Deck.pdf`](./Day4_Payment_Retention_Deck.pdf): 11-slide deck
- `outputs/`: 6 result CSVs (d04_01 to d04_06)
