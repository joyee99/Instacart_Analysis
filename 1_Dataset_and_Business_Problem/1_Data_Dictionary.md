# Data Dictionary

## departments

- `department_id`: unique department identifier
- `department_name`: department name

## aisles

- `aisle_id`: unique aisle identifier
- `aisle_name`: aisle name

## products

- `product_id`: unique product identifier
- `product_name`: product name
- `aisle_id`: related aisle
- `department_id`: related department

## orders

- `order_id`: unique order identifier
- `user_id`: anonymized customer identifier
- `eval_set`: source/split label [identified as a less important metrics for this project and dropped]
- `order_number`: chronological order number for the customer
- `order_dow`: encoded day of week
- `order_hour_of_day`: hour of day
- `days_since_prior_order`: days since previous order

## order_products [`source_dataset`: `prior` or `train`]

- `order_id`: order identifier
- `product_id`: product identifier
- `add_to_cart_order`: position in basket
- `reordered`: whether the product was reordered
