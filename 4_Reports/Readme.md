# Reports

This folder holds the written findings from both phases of the Instacart Market Basket project. Read these if you want the conclusions without opening the SQL scripts or the Power BI file.

## Contents

| Report | Phase | What it covers |
|---|---|---|
| [`1_Instacart_SQL_Analysis_Report.pdf`](1_Instacart_SQL_Analysis_Report.pdf) | Phase 1: SQL | Findings from the 20 business queries across six categories: customer behavior, churn risk and retention, product and basket analysis, reorder behavior, department and aisle performance, and time trends. Every number traces back to a SQL query output. |
| [`2_Instacart Power_Bi_Insights.pdf`](2_Instacart_Power_Bi_Insights.pdf) | Phase 2: Power BI | Key findings from the 8-page dashboard, organized by page. Each finding pairs a takeaway with the figure from the visual that supports it, and the last section connects the dashboard results back to the SQL analysis. |

## How to read them

1. Start with the **SQL Insight Report** for the full analysis and the data caveats behind it.
2. Read the **Power BI Insight Summary** to see which findings the dashboard confirmed or added to.

## Data caveats that apply to both reports

- Customers in the dataset have a minimum of 3 orders, so first-time and second-time shoppers are not represented.
- `days_since_prior_order` is capped at 30 days, so churn figures likely understate true churn.
- The `order_dow` day mapping (Saturday = 0, Sunday = 1) is a community convention, not officially documented.

See [`Data_Cleaning_and_Modelling.pdf`](2_SQL/0_Setup/3_Data_Modelling/2_Data_Cleaning_and_Modelling.pdf) for the full detail.

## Related

- Dashboard file and screenshots: [`../powerbi/`](../powerbi/)
- SQL views and queries: [`../sql/`](../sql/)
- Project overview: [`../README.md`](../README.md)
