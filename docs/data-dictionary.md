# Data dictionary — commerce_sales

Synthetic data generated for demonstration. One row per order line.
Sample file: `data/commerce_sales_sample.csv` (500 rows).

| Column | Type | Description | Example |
|---|---|---|---|
| `order_id` | integer | Unique order identifier | `1001` |
| `date` | date | Order date (2026) | `2026-01-01` |
| `city` | text | Delivery/store city (Morocco) | `Casablanca`, `Rabat`, `Agadir` |
| `category` | text | Product category (FR) | `Électronique`, `Mode`, `Maison`, `Beauté` |
| `product` | text | Product name | `Montre connectée` |
| `channel` | text | Sales channel | `Boutique`, `En ligne`, `Marketplace` |
| `quantity` | integer | Units on this order line | `2` |
| `unit_price_mad` | decimal | Unit price after discount, MAD | `599.00` |
| `revenue_mad` | decimal | Line revenue = quantity × unit price, MAD | `1198.00` |
| `cost_mad` | decimal | Line cost of goods, MAD (basis for margin) | `687.32` |

## Notes

- `revenue_mad` and `cost_mad` are stored at line level so margin measures
  stay simple sums; no calculated columns are needed in the model.
- Discounts are already applied to `unit_price_mad` in the source data.
- In Power Query, set `date` to Date, money columns to Fixed Decimal,
  `quantity`/`order_id` to Whole Number before loading.
