# Day 4 · Payment Speed & Repeat Customers

**In one line:** Boleto is slow and 97% of customers buy only once, but Boleto is not why they don't come back.

## 1. The question

**Lucas Rocha, Head of Growth & FinTech (simulated):** "Marketing wants another R$ 2M to win new customers. But Boleto orders take over a day to approve, and almost nobody buys from us twice. Are we pouring money into a leaky bucket?"

## 2. What I did

1. Measured each payment method's share, approval time and lost orders (Steps 1 to 3).
2. Counted customers who bought once, twice and 3+ times, and the money from each group (Steps 4, 5).
3. Found each customer's first order with `ROW_NUMBER`, and compared repeat rates by how they paid (Step 6).

## 3. What I found

1. **Boleto is slow.** 33.15 hours to approval, 57.13% over a day; credit card 4.65 hours and 7.04%. Boleto is 17.05% of the money.
2. **But it doesn't lose more orders.** Boleto 0.66%, credit card 0.77%.
3. **The bucket does leak.** 97.00% of customers bought once and bring 94.40% of the money. A two-order customer pays R$ 291.03, a one-time buyer R$ 160.76.
4. **Boleto is not the leak.** First-time Boleto and card buyers both came back at 2.99%.

## 4. What the company should do

Move part of the R$ 2M from winning new customers to bringing first-time buyers back, and ask Marketing what one new customer costs.

## How I kept the numbers right

| Rule | Why |
|---|---|
| Steps 1-3: Jan-Jun 2018, per order. Steps 4-6: full history, per customer | Six months is too short to see who comes back. |
| Customers by `customer_unique_id` | `customer_id` is new for every order. |
| One row per order and payment type before joining | An order can have several payment rows. |
| Lost = cancelled or unavailable | Orders still in transit are not lost. |
| First payment = method with the most money in the first order | Some orders mix card and voucher. |

## Limits

- No acquisition cost in the data, so "wasted money" can't be measured.
- Unpaid Boletos are probably not in the data.
- Step 6 shows Boleto doesn't explain repeat buying, not why customers leave.

## Files

- `04_payments_retention_audit.sql`: all queries (Step 1 to Step 6)
- [`Day4_Payment_Retention_Deck.pdf`](./Day4_Payment_Retention_Deck.pdf): deck
- `outputs/`: 6 result CSVs (d04_01 to d04_06)
