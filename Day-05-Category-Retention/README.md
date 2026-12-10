# Day 5 · Where to Spend a Retention Budget

**In one line:** don't spend R$ 2M on Electronics and Office Furniture; their buyers come back less than average. Test a small offer where buyers already return.

## 1. The question

**Marcelo Gomes, Head of Growth (simulated):** "We plan to put our R$ 2M retention budget into Electronics and Office Furniture, because of their high ticket size. Can you run quick numbers and greenlight the spend?"

## 2. What I did

1. Measured average item price and share of sales by category (Step 1).
2. Grouped customers by the category of their first order and measured how many ordered again, also with six months to return (Steps 2, 2b).
3. Measured the 1-star rate on on-time orders and freight per R$ 100 of goods, then put it all in one scorecard (Steps 3 to 5).

## 3. What I found

1. **Electronics is not high-ticket.** R$ 50.88 per item vs R$ 119.25 overall. Office Furniture: R$ 158.68. Together, 3.64% of sales.
2. **Their buyers rarely return.** Overall 3.00%; Office Furniture 2.04%, Electronics 1.71%, home appliances 8.61%.
3. **The gap holds with more time.** Six months to return: Electronics 2.79%, Office Furniture 2.71%, average 3.98%.
4. **Each has its own problem.** Office Furniture: 1 star on 15.94% of on-time orders (average 7.29%). Electronics: R$ 32.70 freight per R$ 100 (average R$ 16.81).

## 4. What the company should do

Hold the R$ 2M. Test a small offer on home appliances buyers, with a similar group that gets no offer, and compare their repeat rates.

## How I kept the numbers right

| Rule | Why |
|---|---|
| Sales, reviews, freight: Jan-Jun 2018, delivered only | Same base as the other days (46,219 items, as in Day 3). |
| Repeat buying: full history, per `customer_unique_id` | Same as Day 4; the overall rate matches (3.00%). |
| Customer's category = first order's priciest item | "Came back" = any second order. |
| One review per order; 1-star rate on on-time orders only | No double counting, and late delivery is taken out as a reason. |
| At least 100 items, reviews or customers | Small groups jump around. |

## Limits

- No margin, cost or marketing data: sales are not profit.
- Past repeat rates don't show how buyers react to an offer; the test is how to find out.

## Files

- `05_category_value_and_repeat_buying.sql`: all queries (Step 0 to Step 5, with 2b)
- [`Day5_Category_Retention_Deck.pdf`](./Day5_Category_Retention_Deck.pdf): deck
- `outputs/`: 7 result CSVs (d05_01 to d05_05, with 02b, 03a and 03b)
