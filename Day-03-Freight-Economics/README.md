# Day 3 · Freight Charges

**In one line:** Olist is not losing cash on freight, because customers pay it; the real problem is high delivery fees for Northeast buyers, who have almost no local sellers.

## 1. The question

**Henrique Silva, Chief Financial Officer (simulated):** "Freight is running at R$ 466K a quarter, and customers complain that delivery fees exceed product prices. Are we bleeding cash on interstate logistics?"

So I had to answer: is freight growing too fast, who pays it, and where is it heaviest?

## 2. What I did

1. Compared freight with sales (GMV) by quarter (Step 1).
2. Counted items whose freight was equal to or above their price (Steps 2, 5).
3. Split items into local (seller and customer in the same state) and interstate, and compared freight per R$ 100 of goods (Steps 3, 4).
4. Found the 10 routes with the most freight, and each state's share of local buying (Steps 6, 7).
5. Checked who pays: for each order, compared the amount paid with item price plus freight (Step 8).

## 3. What I found

1. **Freight is not outpacing sales.** Q1 to Q2: sales +3.8%, freight +1.4%. Freight per R$ 100 of goods fell from R$ 17.02 to R$ 16.62. The R$ 466K is correct (Q2: R$ 466,475), but stable.
2. **Customers pay the freight.** In 99.76% of 40,273 orders the customer paid exactly price plus freight. The other 96 paid more, never less.
3. **Interstate items pay more.** About 60-65% of items cross a state border and carry about 75% of all freight. Q2: R$ 18.92 per R$ 100 interstate, R$ 12.28 local.
4. **Fees above the price are a complaint problem, not a cash problem.** 1,769 items had freight ≥ price; 90% were interstate. Their freight was R$ 43K, 4.7% of all freight.
5. **The Northeast pays most because it has no local sellers.** São Paulo buys 77% of items locally and pays R$ 13.68 per R$ 100. Bahia bought 7 of 1,510 items locally; Northeast states pay R$ 21 to R$ 28.

## 4. What the company should do

1. **Get carrier invoices first.** The data has no carrier cost, so only invoices can show whether Olist loses money on delivery.
2. **Recruit sellers in the Northeast, starting with Bahia.** Success = Bahia's local share and freight per R$ 100, against 0.46% and R$ 20.95 in H1.
3. **Then negotiate the busiest routes.** São Paulo to Rio and to Minas Gerais carry 22% of interstate freight (7,415 items in H1); each R$ 1 cut per item is worth about R$ 7.4K a half-year.

## How I kept the numbers right

| Rule | Why |
|---|---|
| Counted per item (Step 8 per order) | Each item has its own seller state; payments belong to orders. |
| Freight per R$ 100 = freight ÷ item price × 100 | Interstate average freight rose 11% (R$ 22.84 to R$ 25.41), but per R$ 100 it barely moved (18.69 to 18.92): pricier items shipped, rates didn't rise. |
| Items and payments totalled per order before joining | Both tables have several rows per order. |
| No "margin" claim | The first draft treated freight as Olist's cost. `freight_value` is what the customer is charged, so Step 8 was added to prove who pays. |
| Payment match within R$ 0.05; at least 20 items per route | Rounding; same size rule as Day 2. |

## Limits

- No carrier cost and no lost sales in the data.
- Routes are state to state, not distance. The Northeast is also far from São Paulo, so the two effects are mixed.
- 368 items (0.8%) had zero freight, likely free-shipping offers.
- Two quarters only: a direction, not a long trend.

## Files

- `03_logistics_cost_and_corridor_audit.sql`: Step 0 (indexes), then Steps 1 to 8
- [`Day3_Freight_Corridor_Deck.pdf`](./Day3_Freight_Corridor_Deck.pdf): 12-slide deck
- `outputs/`: 8 result CSVs (d03_01 to d03_08). "toxic" in some names means freight ≥ item price.
