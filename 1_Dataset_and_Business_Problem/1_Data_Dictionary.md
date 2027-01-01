# Dataset and Data Dictionary

## 1. About the dataset

This project uses the **Instacart Online Grocery Shopping Dataset (2017)**, a public, anonymized extract of real grocery orders placed through Instacart, a US grocery delivery service. It was released for the Kaggle "Instacart Market Basket Analysis" competition, where the original goal was to predict which previously purchased products a customer would reorder.

Link for Raw Dataset: [Instacart_Dataset](https://www.kaggle.com/datasets/psparks/instacart-market-basket-analysis/data)

It is a transactional dataset: each row records a product inside an order, and each order belongs to a customer with a known order history.

| Item | Approximate size |
|---|---|
| Orders | 3 million+ |
| Customers | ~206,000 |
| Products | ~50,000 |
| Aisles | 134 |
| Departments | 21 |

Each customer has a history of several orders, and for each order the data records the day of week, the hour of day, the days since the customer's previous order, and the products purchased in the order they were added to the cart. Customer-level demographics, prices, and calendar dates are not included.

## 2. What makes it useful for analysis

- **Order sequence per customer** supports retention, loyalty, and churn-risk analysis.
- **Reorder flag per product** supports analysis of habitual versus one-off purchases.
- **Cart position per product** shows which items customers add first.
- **Day and hour of order** supports time-pattern analysis.
- **Product, aisle, and department hierarchy** supports category-level performance analysis.

## 3. Known limitations

- Every customer in the dataset has at least 3 orders, so first-time and second-time shoppers are not represented.
- `days_since_prior_order` is capped at 30 days, so any longer gap appears as 30. Churn figures built on it likely understate true churn.
- The `order_dow` day mapping (Saturday = 0, Sunday = 1) is a community convention. Instacart's documentation does not confirm it.

## 4. Data dictionary

### departments

- `department_id`: unique department identifier
- `department_name`: department name

### aisles

- `aisle_id`: unique aisle identifier
- `aisle_name`: aisle name

### products

- `product_id`: unique product identifier
- `product_name`: product name
- `aisle_id`: related aisle
- `department_id`: related department

### orders

- `order_id`: unique order identifier
- `user_id`: anonymized customer identifier
- `eval_set`: source/split label [identified as a less important metrics for this project and dropped]
- `order_number`: chronological order number for the customer
- `order_dow`: encoded day of week
- `order_hour_of_day`: hour of day
- `days_since_prior_order`: days since previous order

### order_products [`source_dataset`: `prior` or `train`]

- `order_id`: order identifier
- `product_id`: product identifier
- `add_to_cart_order`: position in basket
- `reordered`: whether the product was reordered
