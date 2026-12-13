# 2_SQL: Database Build, Analysis and Reporting Layer

This folder holds everything done **inside SQL Server** for the Instacart Market Basket project: loading the raw data, validating and cleaning it, modelling it, answering business questions, and publishing clean **views** that feed the Power BI dashboard (`5_PowerBi`).

If you only have two minutes, read the [Folder Map](#folder-map) and the [Suggested Reading Order](#suggested-reading-order-for-reviewers).

---

## At a Glance

| | |
|---|---|
| **Database engine** | SQL Server Express (T-SQL, run through SSMS) |
| **Database name** | `SQLProject` |
| **Data loading** | Python (pandas, SQLAlchemy, pyodbc) in a Jupyter notebook |
| **Scale** | 6 source tables, roughly 3.3M orders and 33M+ order-line rows |
| **Customers** | ~206K anonymised users (3 to 100 orders each) |
| **Output** | 6 analysis scripts, 1 index audit, 12 reporting views |

**SQL skills demonstrated:** CTEs, window functions (`DENSE_RANK`, `SUM() OVER()`), multi-table joins, self-joins for market-basket pairs, conditional aggregation, `CASE`-based segmentation, data-type and constraint management (PK/FK), non-clustered covering indexes, staging tables for performance, backup-before-delete data cleaning, and view design for BI.

---

## Folder Map

```
2_SQL/
├── 0_Setup/                  Build the database: load, clean, model
│   ├── 1_SQL_Data_Import.ipynb
│   ├── 2_data_cleaning_script.sql
│   ├── 3_data_modellig_schema.sql
│   └── 4_ERD_Diagram.png
├── 1_Analysis/               Business questions answered in SQL
│   ├── 1_customer_ordering_behavior.sql
│   ├── 2_Product_and_basket_analysis.sql
│   ├── 3_reorder_behavior.sql
│   ├── 4_departments_and_aisles.sql
│   ├── 5_Time_and_Trend_Analysis.sql
│   ├── 6_churn_prediction_analysis.sql
│   └── 7_indexes.sql
├── 2_SQL_Views/              Reporting layer consumed by Power BI
│   └── Views.sql
└── _README.md                 Information about the 2_SQL folder and its contents.
```

The numeric prefixes show the order in which the project was built and the order in which the scripts should be run.

---

## Data Model

The database follows the original Instacart star-like structure: one transaction-line table surrounded by lookup tables.

![ERD](0_Setup/4_ERD_Diagram.png)

| Table | Grain (one row = ...) | Key columns |
|---|---|---|
| `orders` | one customer order | `order_id` (PK), `user_id`, `order_number`, `order_dow`, `order_hour_of_day`, `days_since_prior_order` |
| `order_products` | one product in one order | `order_id` (FK), `product_id` (FK), `add_to_cart_order`, `reordered` |
| `products` | one product | `product_id` (PK), `product_name`, `aisle_id` (FK), `department_id` (FK) |
| `aisles` | one aisle | `aisle_id` (PK), `aisle` |
| `departments` | one department | `department_id` (PK), `department` |

Relationships: `orders` 1 to many `order_products`; `products` 1 to many `order_products`; `aisles` 1 to many `products`; `departments` 1 to many `products`.

---

## `0_Setup/`: Building a Trustworthy Database

This folder takes the raw CSV files to a validated, relational database. Run the files in numeric order.

| File | What it does | Why it matters |
|---|---|---|
| **`1_SQL_Data_Import.ipynb`** | Reads the six Instacart CSVs with pandas and loads them into SQL Server through SQLAlchemy and pyodbc. Large tables are loaded in chunks; `fast_executemany=True` is used for the biggest table. Small lookups (`aisles`, `departments`) are loaded directly. | A 30M+ row table cannot be loaded in one insert. The notebook shows how the load was batched and how it was re-done after a partial load. |
| **`2_data_cleaning_script.sql`** | Profiles every table (row counts, distinct counts, NULL counts, duplicates). Drops the unused `eval_set` column. Checks orphan records across all foreign-key relationships. Finds and removes 75,000 "empty shell" orders that had no products. | Shows a data-quality-first approach: every number used later has been validated here. |
| **`3_data_modellig_schema.sql`** | Corrects column data types, re-creates primary keys, adds foreign keys, and inserts placeholder `'Unknown'` product rows for product IDs that appear in `order_products` but not in `products`. | Enforces referential integrity so joins in the analysis scripts are safe. |
| **`4_ERD_Diagram.png`** | Entity-relationship diagram of the final model. | Quickest way to understand the schema. |

### Data-quality decisions worth noting

- **NULLs in `days_since_prior_order`** (about 6.16% of orders) are not errors. They mark each customer's first order, so they were kept as NULL, not imputed.
- **Orphaned orders:** 75,000 orders had no rows in `order_products`. Before deleting, the script confirmed that no customer would be lost, then used a **backup, dry-run, delete, verify** sequence (backup table: `orders_backup_before_cleanup`).
- **Products never ordered:** 3 products exist in the catalogue but never appear in any order. They were identified and left in place.
- **Unknown products:** product IDs found in orders but missing from the catalogue were added as `'Unknown'` so foreign keys could be enforced, and are excluded from product-pair analysis.

---

## `1_Analysis/`: Business Questions

Each script answers a group of related questions. Queries are numbered, and sub-queries (`1a`, `2b`, ...) provide a summary or a follow-up check on the base query above them.

| Script | Business question | Techniques |
|---|---|---|
| **`1_customer_ordering_behavior.sql`** | How often do customers order, how big are their baskets, and how can they be segmented? | Per-customer aggregation, frequency tiers (Low / Mid / High), five-level customer segmentation, basket-size bins, percentage-of-total with `SUM() OVER()` |
| **`2_Product_and_basket_analysis.sql`** | What sells most, what do customers add to the cart first, and which products are bought together? | `DENSE_RANK` top-N, organic share of top sellers, first-pick vs. best-seller comparison, **market-basket pairs** via a self-join on `popular_products` and `filtered_products` staging tables, catalogue size vs. sales volume per department |
| **`3_reorder_behavior.sql`** | What share of items are reorders, and which products, departments and cart positions drive repeat buying? | Reorder-rate calculation, minimum-volume filters (500+ orders) to avoid noisy rates, department loyalty vs. one-time-purchase split, reorder rate by cart position |
| **`4_departments_and_aisles.sql`** | Which departments and aisles reach the most orders, and which retain customers best? | `COUNT(DISTINCT order_id)` reach as % of all orders, ranked top-10s, covering indexes to speed up the joins |
| **`5_Time_and_Trend_Analysis.sql`** | When do customers order? | Orders by hour, share of orders in the 9:00-16:00 peak window vs. overnight, busiest day of week, average basket size by day |
| **`6_churn_prediction_analysis.sql`** | Which customers look like they are drifting away, and how do the most and least loyal customers differ? | Rule-based churn-risk classification, comparison of the top tier (100 orders) against the minimum tier (3 orders) on basket size and order gap |
| **`7_indexes.sql`** | Which keys and indexes exist in the database? | Queries `sys.indexes` and documents the purpose of each index in comments |

### Definitions used in the analysis

| Term | Definition |
|---|---|
| **Customer segments** | 3 orders = Minimum order buyer, 4-19 = Occasional, 20-49 = Regular, 50-99 = Frequent/Loyal, 100 = Star/Premium |
| **Churn status** | One order only = *One-time*. Longest gap between orders >= 30 days = *Churned*. 15-29 days = *At-risk*. Otherwise *Active* |
| **Basket size** | Number of items in an order (`COUNT(product_id)` per `order_id`) |
| **Reorder rate** | `SUM(reordered) / COUNT(*)` for the product, department or aisle in question |
| **Day of week** | `order_dow` 0 = Saturday ... 6 = Friday. The dataset does not document this officially, so the mapping follows common community convention |

### Dataset caveats

- `days_since_prior_order` is **capped at 30**, so "30" means "30 days or more". Churn labels are therefore a **rule-based risk indicator** built on that cap, not a predictive model.
- Customers have between **3 and 100 orders**. The 100 is a data cap, not a real behavioural ceiling.

### Performance notes

SQL Server Express has tight memory limits, so the heavy queries were tuned:

- **Staging tables** (`popular_products`, `filtered_products`) reduce the basket-pair self-join to the top 300 products in orders with 20 or more items.
- **Covering non-clustered indexes** on `order_products` (`product_id`, `order_id`), `products` (`department_id`, `aisle_id`) speed up department, aisle and basket queries. They are created inside the scripts that need them and listed in `7_indexes.sql`.

---

## `2_SQL_Views/`: The Reporting Layer

**`Views.sql`** contains 12 views. Each view pre-aggregates one analysis so Power BI can load a small, clean table instead of querying 30M+ rows. Every view is followed by `COUNT(*)` and `SELECT *` check queries.

| View | Grain | Used for |
|---|---|---|
| `VW_customer_segment` | per customer | Segment, churn-risk label, basket size, order gap |
| `VW_churn_risk` | per customer | Churn status with longest and average day gap |
| `VW_product_performance` | per product | Orders, reorders, reorder %, average cart position |
| `VW_department_perforrmance` | per department | Orders, unique products, reorder % |
| `VW_aisle_performance` | per aisle | Orders, unique products, reorder % |
| `VW_reorder_by_dept_and_aisles` | per department and aisle | Reorder rate and cart position |
| `VW_reorder_by_cart_position` | per cart position (1-20) | Does the first item added get reordered more? |
| `VW_reorder_by_order_number` | per order number (1-30) | How reorder behaviour matures with customer tenure |
| `VW_trend_by_hour` | per hour of day | Orders, time-of-day bucket, basket size |
| `VW_trend_by_day` | per day of week | Orders, basket size, average gap |
| `VW_trend_heatmap` | per day and hour | Order-volume heatmap |
| `VW_top_pairs` | per product pair | Top 100 products bought together |

> The spellings `VW_department_perforrmance` and the `avg_cart_posiiton` column are kept as-is so they match the Power BI data model.

---

## How to Reproduce

1. Create an empty database named `SQLProject` in SQL Server Express.
2. Download the [Instacart Market Basket dataset](https://www.kaggle.com/c/instacart-market-basket-analysis/data) and run `0_Setup/1_SQL_Data_Import.ipynb`. Update the `server` value in the connection cells to match your instance.
3. Run `0_Setup/2_data_cleaning_script.sql`, then `0_Setup/3_data_modellig_schema.sql`.
4. Run the scripts in `1_Analysis/` in any order. Run **section 3 ("mostly bought together")** of `2_Product_and_basket_analysis.sql` before creating the views, because it builds `filtered_products`.
5. Run `2_SQL_Views/Views.sql` to create the reporting views, then connect Power BI to them.

---

## Suggested Reading Order for Reviewers

1. **`0_Setup/4_ERD_Diagram.png`** to see the data model.
2. **`0_Setup/2_data_cleaning_script.sql`** to see how data quality was handled (the orphaned-orders section is the highlight).
3. **`1_Analysis/2_Product_and_basket_analysis.sql`** for the most advanced SQL (ranking, self-join, staging tables).
4. **`1_Analysis/6_churn_prediction_analysis.sql`** for the business-facing segmentation logic.
5. **`2_SQL_Views/Views.sql`** to see how analysis is turned into a BI-ready layer.
