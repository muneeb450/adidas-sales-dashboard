# Adidas U.S. Sales Analysis — Data-Integrity Audit & Re-Analysis

**By [Muhammad Muneeb Akbar](https://github.com/muneeb450).**

A forensic re-analysis of 9,648 Adidas U.S. retail transactions (Jan 2020 – Dec 2021), built around one
principle: **validate the data before trusting it.**

Applying that principle to a dataset that had already been analysed and dashboarded surfaced two material
defects that every straightforward read of it misses:

- **A systematic 10× decimal defect in `Units Sold`** — affecting 3,886 rows (40% of the file, carrying 96%
  of all revenue). Every per-unit metric computed on this dataset, anywhere, is invalid.
- **The headline "+294% year-over-year growth" is an artifact of data coverage, not business performance.**
  2020 covers 9 states; 2021 covers 46. Amazon does not appear in 2020 at all. The two years are different
  populations and cannot be compared.

Both are proven, not asserted — the identity tests, row counts and reconciliations are below and reproducible
from the notebook. Alongside them, this analysis re-derives every headline KPI on a **revenue-weighted**
basis (the prior analysis averaged per-row margins, weighting a \$12 sale equally with an \$800,000 one),
which changes both the numbers *and* the ranking of retailers. Nine findings and six corrections are
documented below.

## What's mine, what isn't

The **raw dataset** (`AdidasSalesdata.csv`), the **original notebook** (`Analysis_Code.ipynb`) and the
**Power BI dashboard** (`Adidas Sales Dashboard.pbix`) are the work of
[Ashish Raj](https://github.com/AshishRaj97) ([original repo](https://github.com/AshishRaj97/adidas-sales-analysis)),
and are included here **unmodified**, along with his README (preserved as `README_original.md`). They are the
material this project audits.

Everything else — the integrity audit, the cleaning pipeline, the weighted KPI re-derivation, the findings,
the corrections, and the Power BI migration path — is my work.

---

## Project structure

```
.
├── Adidas_Sales_Analysis_Improved.ipynb   # ← MY analysis (start here)
├── data/
│   └── adidas_sales_cleaned.csv           # ← MY cleaned output, Power BI ready (9,644 rows × 21 cols)
├── requirements.txt                       # ← mine
├── README.md                              # ← this file
│
├── AdidasSalesdata.csv                 # source data (Ashish Raj) — unmodified, 9,648 rows
├── Analysis_Code.ipynb                 # original notebook (Ashish Raj) — unmodified, audited below
├── Adidas Sales Dashboard.pbix         # original Power BI dashboard (Ashish Raj) — unmodified
├── Adidas Sales Dashboard.jpg          # dashboard screenshot
├── README_original.md                  # original readme (Ashish Raj) — preserved
└── LICENSE
```

---

## Dataset

`AdidasSalesdata.csv` — one row per sales line item. 9,648 rows × 14 columns, Jan 2020 – Dec 2021.

| Column | Type | Notes |
|---|---|---|
| `Retailer` | text | 6 retailers: West Gear, Foot Locker, Sports Direct, Kohl's, Amazon, Walmart |
| `Retailer ID` | int | Identifier — **not a quantity**; never correlate against it |
| `Invoice Date` | date | Raw format `"Tuesday, October 26, 2021"` (en-US locale dependent) |
| `Region` | text | Midwest, Northeast, South, Southeast, West |
| `State` / `City` | text | 50 states, 52 cities |
| `Gender Type` | text | Men, Women |
| `Product Category` | text | Street Footwear, Athletic Footwear, Apparel |
| `Price per Unit` | int | ⚠️ see integrity note |
| `Units Sold` | int | ⚠️ **unreliable — see integrity note** |
| `Total Sales` | int | Authoritative revenue figure |
| `Operating Profit` | float | Authoritative |
| `Operating Margin` | float | Authoritative; equals `Operating Profit / Total Sales` on 100% of rows |
| `Sales Method` | text | In-store, Online, Outlet |

### ⚠️ Data-integrity note (important)

The file ships three columns that *should* be arithmetically redundant. Testing both identities:

| Identity | Holds on |
|---|---|
| `Operating Profit == Total Sales × Operating Margin` | **100%** of rows |
| `Total Sales == Price per Unit × Units Sold` | only **60%** of rows |

Where the second identity fails, the ratio `Total Sales / (Price × Units)` is **exactly 10.0 — never any
other value.** This is a decimal-place defect affecting 3,886 rows (40% of the file), which together carry
**96% of all revenue**.

`Units Sold` is the culprit: the money columns are mutually consistent, the affected rows have suspiciously
round unit counts (multiples of 25), and the `Total Sales` figures reconcile with the ~$900M the existing
dashboard already reports.

**Consequence:** `Total Sales`, `Operating Profit` and `Operating Margin` are trustworthy and the entire
analysis is built on them. **Any per-unit metric — average selling price, revenue per unit — is invalid on
this dataset.** The cleaned export carries a `Revenue Consistent` boolean flag so the defect stays visible
downstream. We deliberately do *not* rescale the column: which side of the identity is wrong cannot be
proven, and silently multiplying by 10 would fork every KPI away from the published dashboard.

---

## Setup and execution

Requires Python 3.9+ (verified on 3.14.2).

```bash
# 1. Clone
git clone https://github.com/muneeb450/adidas-sales-dashboard.git
cd adidas-sales-dashboard

# 2. Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate          # macOS / Linux
.\.venv\Scripts\Activate.ps1       # Windows PowerShell

# 3. Install dependencies
pip install -r requirements.txt

# 4a. Run the notebook interactively
jupyter lab Adidas_Sales_Analysis_Improved.ipynb

# 4b. …or execute it headlessly end-to-end (this is the validation command)
jupyter nbconvert --to notebook --execute --inplace \
    Adidas_Sales_Analysis_Improved.ipynb --ExecutePreprocessor.timeout=600
```

Run from the **repository root** — the notebook resolves `AdidasSalesdata.csv` relative to the working
directory and raises a clear `FileNotFoundError` if you don't.

Executing the notebook writes `data/adidas_sales_cleaned.csv`.

---

## Cleaning steps

Every rule is explicit, auditable and applied in `clean_sales()` / `add_date_features()` (section 4 of the
notebook). **9,648 → 9,644 rows.**

| # | Step | Effect |
|---|---|---|
| 1 | Parse `Invoice Date` with an explicit `"%A, %B %d, %Y"` format, **no** `errors="coerce"` | The original coerced silently: had inference ever failed, every row would become `NaT` and the whole time series would empty out *with no error*. Now a mismatch raises. |
| 2 | Strip whitespace from all text columns | Defensive; raw file is already clean |
| 3 | Drop **exact** duplicate rows only | 0 removed |
| 4 | **Keep** the 1,686 repeated *business keys* | These are separate line items on one invoice, **not duplicates** — no row repeats across all columns. A reflexive `drop_duplicates(subset=key)` would delete genuine revenue. |
| 5 | Drop void transactions (0 units **and** $0 revenue, yet non-zero margin) | **4 rows removed** — they skew averages and break per-unit metrics |
| 6 | Flag the 10× defect as `Revenue Consistent` | Surfaces the problem instead of hiding it |
| 7 | Recompute `Operating Margin` as `Operating Profit / Total Sales` | Exact, rather than the 2dp-rounded value in the source |
| 8 | Right-size dtypes; derive `Year`, `Month`, `Month Name`, `Quarter`, `Weekday`, `Year-Month` | |
| 9 | Export `Invoice Date` as ISO `YYYY-MM-DD` | The raw format only parses under an en-US locale; ISO is unambiguous everywhere — see Power BI section |

---

## KPIs

Computed on the cleaned dataset. **Margins are revenue-weighted** (`sum(profit) / sum(sales)`), not the
unweighted row average — see the methodology note below.

| KPI | Value |
|---|---|
| Total Sales | **$899.9M** |
| Total Operating Profit | **$332.1M** |
| Profit Margin | **36.9%** |
| Transactions | 9,644 |
| Average Order Value | **$93,312** |
| Avg Profit per Order | $34,439 |
| Units Sold | 2,478,861 *(unreliable — see integrity note)* |
| Date Range | Jan 2020 – Dec 2021 |

These reconcile with the existing dashboard's cards (~$900M / $332M / ~2M units), confirming the cleaned
dataset is a faithful drop-in replacement for the report's source.

> **Methodology note — weighted vs unweighted margin.** The original notebook reported margin as
> `groupby(...)['Operating Margin'].mean()`, the plain average of per-row margins. That weights a \$12 sale
> and an \$800,000 sale equally. The correct aggregate is `sum(profit) / sum(sales)`. The two genuinely
> disagree — Sports Direct is **44.5% unweighted** but **40.7% weighted** — and the *ranking* of retailers
> changes. Several headline figures in the original README (e.g. "online margin 46.4%") are unweighted and
> overstated; the weighted equivalent is 39.0%.

---

## Key findings

**1. Chasing volume erodes profit — the most consistent pattern in the dataset.**
Operating margin correlates *negatively* with transaction size (r = −0.36 vs `Total Sales`). The same
inversion then shows up independently across retailers, regions and channels. This is the signature of
volume discounting.

**2. Online is the margin engine — the clearest commercial opportunity.**
Revenue and margin rank in *exactly reverse order*:

| Sales method | Revenue | Margin |
|---|---|---|
| In-store | **$356.6M** (highest) | **35.8%** (lowest) |
| Outlet | $295.6M | 36.5% |
| Online | $247.7M (lowest) | **39.0%** (highest) |

Physical retail carries rent and staffing that e-commerce does not. Shifting 10% of in-store revenue
(~$35.7M) to online economics would add roughly **$1.1M of profit on sales the business already makes** —
the highest-leverage, lowest-risk move available.

**3. The two biggest retail partners are the least profitable.**
West Gear ($243.0M) and Foot Locker ($220.1M) are just over half of all revenue, yet rank 5th and 4th of 6
on margin (35.3% / 36.7%). Sports Direct sells a third less than West Gear but converts best (40.7%). Margin
negotiation has the most to gain with the big two.

**4. The West sells the most and converts the worst.**
Revenue and margin rank almost exactly opposite by region: the **West** leads revenue ($269.9M) on the
**lowest** margin (33.2%), while the **South** is second-smallest ($144.7M) on the **best** (42.3%). Bringing
the West merely to the national average would add ~**$10M of profit on revenue it already has**. This is a
pricing/channel-mix problem, not a demand problem — a different lever from the original README's
"grow the Midwest" recommendation.

**5. The "+294% YoY growth" is an artifact — do not quote it.**
2020 covers **9 states**; 2021 covers **46**. Amazon is **entirely absent from 2020** and contributes $77.7M
in 2021 — it did not grow, it *appeared*. 2020 holds 1,302 transactions, 2021 holds 8,342. This is retailer
and territory onboarding, not organic growth. The two years are different populations and are not
comparable; only within-2021 comparisons are safe.

**6. Seasonality is a summer story, not a Christmas one.**
July peaks ($95.5M), March troughs ($56.8M) — a **68% peak-to-trough spread**. December is strong but not
dominant. Concentrating inventory and campaign spend on Q4 would miss where the money actually is.

**7. Revenue is geographically concentrated.**
The top 10 of 50 states carry **42%** of national revenue (New York, California, Florida, Texas leading). A
5% lift in the top 10 outweighs a 50% lift in the bottom 10.

**8. Weak cities are low-*volume*, not low-*margin*.**
Omaha is the smallest city by revenue ($5.9M) yet earns **41.1%** — better than Charleston, New York *or* San
Francisco. Nothing says the small cities are structurally unprofitable; they are under-penetrated, so they
are expansion candidates rather than closure candidates. The real watch-list item is **San Francisco**: 3rd
by revenue on a worst-in-class **29.7%** margin.

**9. Gender drives product strategy.**
Men's Street Footwear ($208.8M) and Women's Apparel ($179.0M) are the two anchor cells. Category margins sit
within ~3 points of each other, so *category* choice drives revenue, not profitability — the gender split is
where the signal is.

### Analytical corrections to the original

| Original claim | Correction |
|---|---|
| "Overall growth in sales and profit from 2020 to 2021" | Coverage artifact (9 → 46 states); not organic growth |
| "Sports Direct has the highest operating margin (44.5%)" | 44.5% is *unweighted*; revenue-weighted it is **40.7%** |
| "Online sales yield the highest operating margin (46.4%)" | Unweighted; the weighted figure is **39.0%** (direction holds, magnitude overstated by 7 pts) |
| "Total Sales and Operating Profit have a very strong positive correlation (0.96)" | True, but an *identity* rather than a finding — profit is *defined* as sales × margin |
| "Some retailers show pricing patterns negatively correlated with Retailer ID" | `Retailer ID` is an arbitrary identifier; correlating against it is meaningless |
| Charts use dual y-axes and pie charts | Replaced with shared-axis panels and bars on a common baseline |

---

## Power BI

The dashboard (`Adidas Sales Dashboard.pbix`) currently points at the **raw** CSV. To repoint it at the
cleaned dataset:

### What's inside the `.pbix`

Inspected read-only by treating the `.pbix` as the ZIP container it is (no binary editing — the file is
unmodified). Findings:

- The model contains **one table, named `adidas`** — no relationships, no separate date table.
- Its 13 visuals (4 KPI cards, 5 slicers, a line chart, a line-and-stacked-column combo, a donut and a
  clustered column) bind to these fields:
  `Retailer` · `Invoice Date` · `Region` · `State` · `City` · `Gender Type` · `Product Category` ·
  `Units Sold` · `Total Sales` · `Operating Profit` · `Operating Margin` · `Sales Method` · **`Month`**
- `Month` is **not** a column in the raw CSV — it was derived in Power Query. The cleaned export therefore
  **includes a `Month` column (integer 1–12)** so the existing visuals resolve against it.
- The M source path lives inside the compressed `DataModel` part and is not readable as text; Power BI
  Desktop will show it under **Data source settings**.

### Reconnecting `data/adidas_sales_cleaned.csv`

1. Open `Adidas Sales Dashboard.pbix` in **Power BI Desktop**.
2. **Home → Transform data → Data source settings.**
3. Select the existing `AdidasSalesdata.csv` source → **Change Source…** → browse to
   `data/adidas_sales_cleaned.csv` → **OK → Close**.
4. **Home → Transform data** to open Power Query Editor, and select the **`adidas`** query.
   - ⚠️ **Do not rename the query.** All 13 visuals bind to the table name `adidas`; renaming it breaks
     every one of them.
   - Confirm `Invoice Date` has type **Date** (the cleaned file uses ISO `YYYY-MM-DD`, which parses under any
     locale — unlike the raw file's `"Tuesday, October 26, 2021"`, which requires en-US).
   - **If you hit a "column `Month` already exists" error:** the query has an existing *Added Custom* /
     *Inserted Month* step, and the cleaned CSV now supplies `Month` directly. Delete that redundant step
     from **Applied Steps** — the column arrives from the source instead.
5. **Close & Apply.**
6. **Home → Refresh.**

The four KPI cards should still read ~**$900M** sales, **$332M** profit, **36.9%** margin and ~**2.0M** units
— cleaning does not move them, because the 4 rows removed were $0 voids.

### Optional improvements now available

The cleaned CSV adds columns the original model didn't have:

- **`Revenue Consistent`** — add as a slicer to filter to the 60% of rows where `Units Sold` is trustworthy.
  Any unit-based visual should be filtered this way; revenue/profit visuals need no filter.
- **`Year`, `Quarter`, `Month Name`, `Weekday`, `Year-Month`** — drop-in fields for date-hierarchy visuals.
  Sort `Month Name` by `Month` (**Column tools → Sort by column**) so it orders Jan→Dec rather than
  alphabetically.

---

## Validation

The notebook executes top-to-bottom with **zero errors** from a clean virtual environment, and asserts its
own output: after writing `data/adidas_sales_cleaned.csv` it reads the file back and checks schema, column
order, row count, null count, and that total revenue and profit are unchanged by the round-trip.

```bash
jupyter nbconvert --to notebook --execute --inplace \
    Adidas_Sales_Analysis_Improved.ipynb --ExecutePreprocessor.timeout=600
```

---

## Credits and license

Analysis, cleaning pipeline, integrity audit and documentation by
**[Muhammad Muneeb Akbar](https://github.com/muneeb450)**.

Source dataset, original notebook and Power BI dashboard by
**[Ashish Raj](https://github.com/AshishRaj97)** —
[adidas-sales-analysis](https://github.com/AshishRaj97/adidas-sales-analysis), included unmodified under the
terms of its MIT license.

Released under the MIT license — see `LICENSE`.
