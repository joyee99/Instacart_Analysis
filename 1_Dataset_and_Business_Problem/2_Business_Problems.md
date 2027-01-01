# Business Problem

## Context

Instacart wants to improve customer retention, basket size, reorder rate, and personalized recommendations using its historical order data. An online grocery service depends on repeat purchases, so it needs to know how customers order, which products and categories they return to, when they shop, and which customers are drifting away.

The business holds millions of order records but no consolidated view of this behavior. Without one, retention, merchandising, and promotion decisions rest on intuition instead of evidence.

## Problem statement

> How can Instacart use its order history to understand customer ordering behavior, product affinity, reorder patterns, category performance, time-based demand, and churn risk, and turn those answers into actions for cross-sell, repeat-purchase campaigns, inventory planning, discount targeting, and category growth?

## Goals and the analysis that informs each

| Business goal | Analysis that informs it |
|---|---|
| Improve customer retention | Churn risk classification, customer segmentation, order frequency |
| Increase basket size | Basket size by segment and day, frequently bought together pairs |
| Raise reorder percentage | Reorder rate by product, department, aisle, cart position, and order sequence |
| Personalize recommendations | Product pairs, first-pick items, top products and aisles |

## Actions the analysis supports

| Action | Evidence |
|---|---|
| Cross-sell recommendations | Frequently bought together product pairs |
| Repeat-purchase and win-back campaigns | At-risk and long-gap customers, reorder behavior |
| Inventory planning | Highest-reorder products, peak ordering days and hours |
| Discount and promotion targeting | Customer segments, weekday demand dips, peak-hour timing |
| Category growth decisions | Department and aisle volume versus catalog size and reorder rate |

## Business questions and where they are answered

Query numbers refer to the [SQL Insight Report](4_Reports/1_Instacart_SQL_Analysis_Report.pdf). Page names refer to the [Power BI dashboard](3_PowerBi/1_Dashboard.pbix).

| Category | Business question | SQL report | Power BI page |
|---|---|---|---|
| **Customer Behavior** | How are customers distributed by order frequency and segment? | Q2, Q3 | Customer Behavior |
| | How do basket size and order gap differ between segments? | Q4, Q21 (two extreme segments) | Customer Behavior (all segments) |
| **Churn Risk & Retention** | How many customers are active, at risk, or lapsed? | Q20 | Churn Risk & Retention |
| | How much order volume sits with at-risk customers? | Not covered | Churn Risk & Retention |
| **Product & Basket** | Which products lead in volume, and which are first in the cart? | Q5, Q6 | Product & Basket Analysis |
| | Which products have the highest reorder rates? | Q11 | Product & Basket Analysis |
| | Which products are bought together most often? | Q7 | Product & Basket Analysis |
| **Reorder Behavior** | What share of items are reordered, and does cart position matter? | Q10, Q13 | Department & Aisle Performance |
| | How does reorder rate change as a customer places more orders? | Not covered | Reorder Behavior |
| **Department & Aisle** | Which departments and aisles drive volume? | Q9, Q14, Q15 | Department & Aisle Performance |
| | Which departments and aisles earn repeat purchases? | Q8, Q12, Q16 | Department & Aisle Performance |
| **Time Trends** | Which days and hours see the most orders and the largest baskets? | Q17, Q18, Q19 | Time Trends |
| | How do day and hour interact? | Not covered | Time Trends (heatmap) |

## Approach

1. **SQL analysis (SQL Server).** The raw order data was loaded, validated, and cleaned. Business queries answer the questions above, and eleven pre-aggregated views were built, each shaped to the chart it feeds.
2. **Power BI dashboard.** The views feed an 8-page interactive dashboard: an overview page, one page per category, and a data quality page. Measures rebuild rates and averages with weighted calculations so numbers stay correct when filtered or totaled.

## Deliverables

- SQL scripts: business queries and reporting views
- Interactive Power BI dashboard (8 pages)
- SQL insight report with a prioritized recommendation summary
- Power BI insight summary
- Data dictionary, data model documentation, and DAX measures reference

## Scope and limitations

- Every customer has at least 3 orders, so first-time and second-time shoppers are not represented.
- Days since the previous order is capped at 30. The "churned" share therefore measures customers whose longest gap reached the cap, not a true churn rate.
- The day-of-week encoding (Saturday = 0, Sunday = 1) follows community convention and is not confirmed by the data provider.
- The dataset has no prices, revenue, or customer demographics, so findings describe behavior and volume, not financial impact.
- Reorder rates for low-volume products can be distorted by small samples, so volume thresholds are applied where that risk is highest.
