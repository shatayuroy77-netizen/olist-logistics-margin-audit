# Day 5 · Where to Spend a Retention Budget

**In one line:** don't spend R$ 2M on Electronics and Office Furniture; their buyers come back less than average. Test a small offer where buyers already return.

## 1. The question

**Marcelo Gomes, Head of Growth (simulated):** "We plan to put our R$ 2M retention budget into Electronics and Office Furniture, because of their high ticket size. Can you run quick numbers and greenlight the spend?"

So I had to answer: are these categories really high-ticket, and do their buyers come back?

## 2. What I did

1. Measured average item price and share of sales for every category (Step 1).
2. Grouped customers by the category of their first order and measured how many ordered again, then repeated it for customers who had six months to return (Steps 2, 2b).
3. Measured the 1-star rate on orders that arrived on time, and freight per R$ 100 of goods, by category (Steps 3, 4).
4. Put the two categories, two strong ones and the overall average side by side in one scorecard (Step 5).

## 3. What I found

1. **Electronics is not high-ticket.** R$ 50.88 per item in H1 2018, against R$ 119.25 for all items. Office Furniture: R$ 158.68. Together they are 3.64% of sales (ranks 14 and 20).
2. **Their buyers rarely return.** Overall, 3.00% of customers order again. Office Furniture starters: 2.04%. Electronics: 1.71%. Home appliances: 8.61%. Fashion bags: 5.61%.
3. **The gap holds with more time.** With six months to return: Electronics 2.79%, Office Furniture 2.71%, average 3.98%, home appliances 9.09%.
4. **Each has its own problem.** Office Furniture gets 1 star on 15.94% of on-time orders, twice the 7.29% average: a product or seller problem. Electronics pays R$ 32.70 freight per R$ 100, twice the R$ 16.81 average: cheap items still pay a full delivery charge.

## 4. What the company should do

1. **Don't commit R$ 2M here.** Over the 3,687 customers who started with these categories, that is R$ 542 each.
2. **Run a small test where buyers already return.** Give home appliances and fashion bags buyers an offer, and keep a similar group without one. Success = the gap in repeat rate between the two groups.
3. **Fix Office Furniture first.** Find the sellers and products behind the on-time 1-star reviews, as in Day 2.
4. **For Electronics, test cheaper shipping,** such as a free-shipping threshold.

## How I kept the numbers right

| Rule | Why |
|---|---|
| Sales, reviews, freight: Jan-Jun 2018, delivered only | Same base as the other days (46,219 items, as in Day 3). The first draft used 2016-2018. |
| Repeat buying: full history, per `customer_unique_id` | Same as Day 4; the overall rate matches (3.00%). |
| Customer's category = first order's priciest item | Groups customers by how they started. "Came back" = any second order. |
| Average price = total sales ÷ total items | Not an average of averages. |
| One review per order before joining | The first draft counted a review once per item: 267 one-star of 1,133 is 23.6%, but its rate column said 17.60%. |
| 1-star rate on on-time orders only | Takes late delivery out as a reason. |
| At least 100 items, reviews or customers | Small groups jump around. |

## Limits

- No margin, cost or marketing data: sales are not profit.
- Past repeat rates don't show how buyers react to an offer; the test is how to find out.
- 322 of 40,273 orders (0.80%) have two categories and share one review.
- Computers (R$ 816.40 per item) had only 52 items, so its figures are a hint.

## Files

- `05_category_value_and_repeat_buying.sql`: all queries in order (Step 0 to Step 5, with 2b)
- [`Day5_Category_Retention_Deck.pdf`](./Day5_Category_Retention_Deck.pdf): 10-slide deck
- `outputs/`: 7 result CSVs (d05_01 to d05_05, with 02b, 03a and 03b)
