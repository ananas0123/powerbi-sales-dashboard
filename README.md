# Power BI Sales Dashboard

A two-page Power BI dashboard that turns raw commerce order data into the
numbers a sales manager actually checks every week: revenue, orders, average
basket, margin, and where the money comes from (category, city, channel,
product).

**Data note:** everything in this repository is synthetic. The sample file
contains 500 generated orders for a fictional Moroccan retailer; no client or
employer data is used anywhere.

## The problem

The typical starting point for this kind of project is a folder of Excel
exports: one file per month, inconsistent category names, no margin view, and
a weekly report assembled by hand. This dashboard replaces that with a single
model that refreshes from the source file and answers the recurring questions
in seconds, with slicers instead of new pivot tables.

## Dashboard pages

### Page 1 — Overview ("Vue d'ensemble")

- KPI cards: Revenue, Orders, Avg Basket, Margin %
- Line chart: revenue by month (with month-over-month change in the tooltip)
- Bar charts: revenue by category, revenue by city
- Slicers: month, category, channel

### Page 2 — Products ("Produits")

- Table: product, units sold, revenue, margin % (sorted by revenue)
- Bar chart: top 10 products by revenue
- Donut: revenue share by channel (Boutique / En ligne / Marketplace)

## Data model

Star-schema style, kept deliberately simple:

```
        Date (calculated table)
          |
          | 1:*  on date
          v
   commerce_sales (fact, one row per order line)
```

- `commerce_sales` — fact table, see [docs/data-dictionary.md](docs/data-dictionary.md)
- `Date` — calculated calendar table, marked as the model's date table so
  time-intelligence measures (MoM, same period last year) work correctly
- Category, city, channel and product are kept as attributes on the fact table
  for this size of model; in a production model they would become dimension
  tables.

## DAX measures

All measures live in [dax/measures.dax](dax/measures.dax). Summary:

| Measure | Definition |
|---|---|
| Revenue | `SUM(commerce_sales[revenue_mad])` |
| Cost | `SUM(commerce_sales[cost_mad])` |
| Margin | `[Revenue] - [Cost]` |
| Margin % | `DIVIDE([Margin], [Revenue])` |
| Orders | `COUNTROWS(commerce_sales)` |
| Avg Basket | `DIVIDE([Revenue], [Orders])` |
| Units Sold | `SUM(commerce_sales[quantity])` |
| Revenue PY | `CALCULATE([Revenue], SAMEPERIODLASTYEAR('Date'[Date]))` |
| Revenue MoM % | Revenue vs. previous month via `DATEADD(..., -1, MONTH)` |

Number formats: `#,##0 "MAD"` for money, `0.0%` for percentages.

## How to rebuild it in Power BI Desktop

1. **Get Data → Text/CSV** → `data/commerce_sales_sample.csv`.
   Set `date` to Date type and the money/quantity columns to decimal/whole
   number in Power Query.
2. **Modelling → New Table** and paste the `Date` table definition from
   [dax/measures.dax](dax/measures.dax). Mark it as a date table
   (Table tools → Mark as date table → `Date[Date]`).
3. Create the relationship `Date[Date]` → `commerce_sales[date]`.
4. **Modelling → New Measure** for each measure in `dax/measures.dax`
   (or paste them into a measures table).
5. Build the two pages as described above. Slicers: `Date[Month]`,
   `commerce_sales[category]`, `commerce_sales[channel]`.
6. Optional: apply a restrained theme (near-white background, one accent
   colour, thin borders) so the report reads like a data product, not a
   poster.

The sample is 500 rows; the full synthetic set used for the demo screenshots
is 6,856 orders over 12 months (~5.57M MAD revenue). The model is unchanged
at that size.

## Screenshots

> Placeholder — dashboard screenshots (Page 1 Overview, Page 2 Products,
> synthetic data) will be added under `screenshots/` once exported from
> Power BI Desktop.

## Skills demonstrated

Power BI, DAX (time intelligence, DIVIDE-safe ratios), Power Query data
typing/cleaning, star-schema modelling, KPI design, Moroccan retail context
(cities, MAD, FR category labels).

## Author

Anas Amil — Data Engineer & Analyst (Power BI / Python / SQL / LLM).
GitHub: [ananas0123](https://github.com/ananas0123)
