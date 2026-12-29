# Cleaning Decisions — DataCo Supply Chain
Date: December 29, 2026 Tuesday
Based on: docs/data_profiling.md
Dataset: 180,519 order lines, 53 raw columns, order period 2015-01-01 to 2018-01-31

## 1. Columns dropped
| Column                | Reason                                            | Evidence                          |
|-----------------------|---------------------------------------------------|-----------------------------------|
| Customer Email        | Personal data, not needed for analysis            | Identified in profiling           |
| Customer Password     | Personal data, never publish                      | Identified in profiling           |
| Customer Fname        | Personal data                                     | Identified in profiling           |
| Customer Lname        | Personal data                                     | 8 missing values                  |
| Customer Street       | Personal data                                     | Identified in profiling           |
| Product Description   | Empty column                                      | 100% missing (180,519 of 180,519) |
| Product Image         | URL, not analytical                               | Profiling                         |
| Latitude              | Not needed; city/state/region/market are enough   | Project scope                     |
| Longitude             | Not needed; city/state/region/market are enough   | Project scope                     |
| Benefit per order     | Exact duplicate of Order Profit Per Order         | Equal in 100% of rows             |
| Product Price         | Exact duplicate of Order Item Product Price       | Equal in 100% of rows             |
| Late_delivery_risk    | Duplicate of Delivery Status "Late delivery"      | Matches exactly, 98,977 lines     |
| Order Customer Id     | Exact duplicate of Customer Id                    | Equal in 100% of rows             |
| Order Item Cardprod Id| Exact duplicate of Product Card Id                | Equal in 100% of rows             |
| Product Category Id   | Exact duplicate of Category Id                    | Equal in 100% of rows             |

## 2. Columns renamed
| Raw name                      | Clean name                |
|-------------------------------|---------------------------|
| Type                          | payment_type              |
| Days for shipping (real)      | shipping_days_actual      |
| Days for shipment (scheduled) | shipping_days_scheduled   |
| Sales per customer            | sales_per_customer        |
| Delivery Status               | delivery_status           |
| Category Id                   | category_id               |
| Category Name                 | category_name             |
| Customer City                 | customer_city             |
| Customer Country              | customer_country          |
| Customer Id                   | customer_id               |
| Customer Segment              | customer_segment          |
| Customer State                | customer_state            |
| Customer Zipcode              | customer_zipcode          |
| Department Id                 | department_id             |
| Department Name               | department_name           |
| Market                        | market                    |
| Order City                    | order_city                |
| Order Country                 | order_country             |
| order date (DateOrders)       | order_date                |
| Order Id                      | order_id                  |
| Order Item Discount           | order_item_discount       |
| Order Item Discount Rate      | order_item_discount_rate  |
| Order Item Id                 | order_item_id             |
| Order Item Product Price      | order_item_product_price  |
| Order Item Profit Ratio       | order_item_profit_ratio   |
| Order Item Quantity           | order_item_quantity       |
| Sales                         | sales                     |
| Order Item Total              | order_item_total          |
| Order Profit Per Order        | order_item_profit         |
| Order Region                  | order_region              |
| Order State                   | order_state               |
| Order Status                  | order_status              |
| Order Zipcode                 | order_zipcode             |
| Product Card Id               | product_id                |
| Product Name                  | product_name              |
| Product Status                | product_status            |
| shipping date (DateOrders)    | shipping_date             |
| Shipping Mode                 | shipping_mode             |

## 3. Type fixes
- Zipcodes kept as text; missing stays missing, never filled with 0.
- ID columns kept as integers.
- Money, discount, quantity and shipping-day columns kept numeric.
- Text categories trimmed and kept with original values (statuses, segment, market, shipping mode).
  
## 4. Missing values
- Product Description: dropped, 100% missing.
- Order Zipcode: 86.24% missing. Decision: keep the column, do not use it for analysis, do not fill it.
- Customer Zipcode: 3 missing. Decision: leave missing.
- Customer Lname: 8 missing, dropped as personal data anyway.
- No other missing values found in profiling.
  
## 5. Rows: keep all, flag, filter in KPIs (recommended approach — confirm or argue otherwise)
Decision: no rows deleted in cleaning. All 180,519 order lines are kept.
Flags added: is_completed_or_closed, is_canceled, is_suspected_fraud, is_shipping_canceled, is_late.
KPI definitions will state exactly which statuses count for revenue/profit and which count for delivery performance, with a sensitivity comparison.

## 6. Money fields and double-counting rule
Evidence:
- Benefit per order equals Order Profit Per Order in 100% of rows, so only one profit field is kept: order_item_profit.
- Profit varies per line inside an order (mean 2.74 unique values per order), so summing order_item_profit across order lines gives total profit and is not double-counting.
- Sales equals Order Item Total plus Order Item Discount within 1 cent rounding, and Order Item Total equals price x quantity minus discount within 1 cent rounding.
- Therefore Sales is gross sales and Order Item Total is net revenue after discount.
- Order Item Profit Ratio equals profit divided by Order Item Total within rounding (difference mean about -0.0002), not profit divided by Sales.
  
Trusted fields: net revenue = order_item_total, gross sales = sales, profit = order_item_profit.

## 7. Outliers and impossible values
Evidence:
- Quantity <= 0: 0 rows.
- Discount rate outside 0-1: 0 rows.
- Shipping date before order date: 0 rows.
- Loss-making lines (profit below 0): 18.71% of lines.
- No full duplicate rows; Order Item Id is unique for all 180,519 lines.

Decision: no silent deletion. Loss-making lines are kept because they are a real business finding, not a data error.

## 8. Open questions / limitations
- Payment type is locked to order status groups (CASH always CLOSED; DEBIT only COMPLETE/ON_HOLD; PAYMENT only PAYMENT_REVIEW/PENDING_PAYMENT; TRANSFER only CANCELED/PENDING/PROCESSING/SUSPECTED_FRAUD), so payment type and status cannot be treated as independent explanations.
- Order Zipcode is mostly missing, so zipcode-level analysis is not possible.
- Data ends 2018-01-31, so findings describe 2015-2018, not current operations.
- Meaning of sales_per_customer still needs checking before using it in any KPI.
- Order Status x Delivery Status relationship still to be documented.