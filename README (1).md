# Retail Sales Analysis — revenue drivers, and what this data cannot tell you

One repo for a single retail dataset: the cleaned data, the analysis notebook, the Power BI model and an Excel dashboard — instead of four repos that each held one piece of it.

**The data:** 12,575 transactions, 1 January 2022 → 18 January 2025, eight categories, three payment methods, two channels. Item names are anonymised codes (`Item_25_FUR`), so this is a scrubbed or practice extract — the method is the deliverable, not a business recommendation.

**Cleaning:** 1,213 rows (9.65%) are incomplete — every one of them missing the item code *and* the line total. They are dropped once, deliberately, leaving **11,362 complete rows**, which is what every figure below uses.

## Headline numbers

| Metric | Value |
|---|---|
| Revenue (complete rows) | 1,472,998.50 |
| Transactions | 11,362 |
| Average basket | 129.64 |
| Median basket | 108.50 |
| Period | Jan 2022 – Jan 2025 (37 months) |
| Monthly revenue | mean ≈ 39,800 · range 24,212 – 50,525 |
| Top category | Butchers — 197,426 |
| Bottom category | Milk Products — 170,748 |

## What the analysis found

1. **Revenue is flat, and that is the finding.** 37 months inside a narrow band, no upward drift. Drawing a trend line through this would be inventing one.
2. **January is modestly strong — +4.5%** against other months. It is the best month of 2022 and 2023, but December 2024 beats January 2024. A weaker claim than "peak season", and the one the data supports.
3. **Cash is the largest payment method by value** — 34.9%, ahead of credit card (32.7%) and digital wallet (32.5%).
4. **Online and in-store are at parity** — 50.9% / 49.1%. Channel is not a lever here.
5. **Category mix is unusually even** — 15.6% from the top category to the bottom. When eight categories sit within 16% of each other, category is not the growth lever; basket size and footfall are.
6. **Discounting does not lift basket size** — 130.72 average on discounted transactions against 130.13 at full price. Half of all recorded transactions carried a discount and it bought nothing measurable.

## What this data cannot answer

- **Discount cost.** The dataset records *whether* a discount applied, never *how much*. Any "discounts cost us X" figure would be invented.
- **Profit or margin.** There is no cost column, so revenue is the only financial measure available.
- **Customer retention.** `Customer ID` exists but carries no purchase-history structure, so churn cannot be measured from it.
- **Product performance.** `Item` is an anonymised code, so "best seller" means "best-selling code".
- **Growth.** The last month is 18 days long. Averaging it with full months is the fastest way to fake a decline.

## Integrity check

Price × quantity equals `Total Spent` **exactly** for all 11,362 kept rows — difference of zero at the mean, median, minimum and maximum. The only rows that failed to reconcile were the 1,213 incomplete ones removed on purpose. No hidden tax or second discount layer is buried in the line totals.

## What is in this repo

| File | What it is |
|---|---|
| `Retail_Sales_Analysis.ipynb` | the notebook — every cell executed, charts included, runs top to bottom on the raw CSV |
| `retail_store_sales_raw.csv` | the raw extract, 12,575 rows |
| `cleaned_retail_sales.csv` | the earlier cleaned version, with Year / Month / Day-of-week added |
| `Retail_Sales_Performance_Dashboard.xlsx` | Excel workbook: `Dashboard` sheet with KPI block and three native charts, plus the pivot sheet and raw data |
| `Retail_Sales_Dashboard.pbix` | Power BI model (needs Power BI Desktop — GitHub cannot preview .pbix) |

## Reproduce it

```bash
git clone https://github.com/Thescientist-LR/retail-sales-analysis
cd retail-sales-analysis
pip install pandas matplotlib
jupyter notebook Retail_Sales_Analysis.ipynb
```

The notebook reads `retail_store_sales_raw.csv` from the repo root and needs nothing else.

## What I would do next

1. Get a **discount rate column** from the source system. Without it, the most interesting question in this dataset is unanswerable.
2. Add a `cost` column so margin can be computed — 34.9% of revenue arriving as cash is a very different business depending on what those items cost.
3. Replace the anonymised item codes with real names, then redo the product section — that is where the actionable finding probably hides.
