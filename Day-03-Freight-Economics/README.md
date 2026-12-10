# Day 3 · Freight Charges

**In one line:** Olist is not losing cash on freight, because customers pay it; the real problem is high fees for Northeast buyers, who have almost no local sellers.

## 1. The question

**Henrique Silva, Chief Financial Officer (simulated):** "Freight is running at R$ 466K a quarter, and customers complain that delivery fees exceed product prices. Are we bleeding cash on interstate logistics?"

## 2. What I did

1. Compared freight with sales by quarter (Step 1).
2. Counted items whose freight was equal to or above their price (Steps 2, 5).
3. Compared local and interstate freight per R$ 100 of goods, the top routes and each state's local buying (Steps 3, 4, 6, 7).
4. Checked who pays: amount paid vs price plus freight, per order (Step 8).

## 3. What I found

1. **Freight is not outpacing sales.** Q1 to Q2: sales +3.8%, freight +1.4%. Per R$ 100 of goods, R$ 17.02 fell to R$ 16.62. The R$ 466K is right (Q2: R$ 466,475), but stable.
2. **Customers pay the freight.** In 99.76% of 40,273 orders, the customer paid exactly price plus freight.
3. **Interstate items pay more.** They are about 60-65% of items and about 75% of freight. Q2: R$ 18.92 per R$ 100 interstate, R$ 12.28 local.
4. **Fees above the price are a complaint problem, not a cash problem.** 1,769 items (90% interstate), R$ 43K of freight, 4.7% of the total.
5. **The Northeast pays most because it has no local sellers.** São Paulo buys 77% locally and pays R$ 13.68 per R$ 100. Bahia bought 7 of 1,510 items locally; Northeast states pay R$ 21 to R$ 28.

## 4. What the company should do

Get carrier invoices before calling it a cash problem, and recruit sellers in the Northeast, starting with Bahia.

## How I kept the numbers right

| Rule | Why |
|---|---|
| Per item (Step 8 per order) | Each item has its own seller state; payments belong to orders. |
| Freight per R$ 100 of goods | Interstate average freight rose 11%, but per R$ 100 barely moved (18.69 to 18.92): pricier items, not higher rates. |
| Totalled per order before joining | Items and payments have several rows per order. |
| No "margin" claim | `freight_value` is what the customer is charged, not Olist's cost; Step 8 proves who pays. |

## Limits

- No carrier cost and no lost sales in the data.
- Routes are state to state, not distance, so distance and missing sellers are mixed.
- Two quarters only.

## Files

- `03_logistics_cost_and_corridor_audit.sql`: Step 0 (indexes), then Steps 1 to 8
- [`Day3_Freight_Corridor_Deck.pdf`](./Day3_Freight_Corridor_Deck.pdf): deck
- `outputs/`: 8 result CSVs (d03_01 to d03_08). "toxic" in some names means freight ≥ item price.
