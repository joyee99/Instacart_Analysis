# DAX Measures Reference

All measures live in a single `_Measures` table, organized into display folders by dashboard page. Because the SQL views are already pre-aggregated, DAX here does **re-aggregation and filtering**, not business logic.

---

## Design principles (the "why" behind every measure)

| Principle | What it means | Why it matters |
|---|---|---|
| **Weighted averages, not `AVERAGE()`** | Averages and rates are rebuilt as `SUM()/SUM()` or weighted by `total_orders` | The source columns are already averages. Averaging them again gives a low-volume row the same weight as a high-volume one (average of averages). |
| **`ALL()` in percentage denominators** | The denominator ignores the filter on the category being measured | Without it, a visual already filtered to one category returns 100%. |
| **`DIVIDE()` instead of `/`** | Safe division | Returns blank instead of an error when the denominator is zero. |
| **One shared measure, reused across pages** | Customer-grain measures are written once and reused via the 1:1 relationship between `VW_1_customer_segment` and `VW_2_churn_risk` | Avoids duplicate measures that can silently drift apart. |
| **Parameter-driven thresholds** | What-If parameters feed measures that return `BLANK()` below a minimum volume | Prevents small-sample noise (e.g. a product with 2 orders showing a 100% reorder rate) from topping rankings. |

---

## Customer Behavior

```dax
Total Customers = DISTINCTCOUNT(VW_1_customer_segment[user_id])

Total Orders = SUM(VW_1_customer_segment[total_orders])

Avg Orders per Customer = DIVIDE([Total Orders], [Total Customers])

Avg Basket Size =
DIVIDE(
    SUM(VW_1_customer_segment[total_basket_size]),
    SUM(VW_1_customer_segment[total_orders])
)

Avg Days Between Orders =
DIVIDE(
    SUMX(VW_1_customer_segment,
         VW_1_customer_segment[avg_days_gap] * VW_1_customer_segment[total_orders]),
    SUM(VW_1_customer_segment[total_orders])
)

% of Customers in Segment =
DIVIDE(
    DISTINCTCOUNT(VW_1_customer_segment[user_id]),
    CALCULATE(DISTINCTCOUNT(VW_1_customer_segment[user_id]),
              ALL(VW_1_customer_segment[customer_segment]))
)
```

**Interview note:** `Avg Days Between Orders` is weighted by `total_orders` because `avg_days_gap` is already a per-customer average.

---

## Churn Risk & Retention

```dax
% Orders by At-Risk Customers =
DIVIDE(
    CALCULATE(SUM(VW_2_churn_risk[total_orders]),
              VW_2_churn_risk[churn_status] = "At-risk"),
    CALCULATE(SUM(VW_2_churn_risk[total_orders]),
              ALL(VW_2_churn_risk[churn_status]))
)

Avg Longest Day Gap = AVERAGE(VW_2_churn_risk[longest_day_gap])
```

**Interview note:** `longest_day_gap` is a per-customer maximum, so it can't be weighted like a rate. It is reported as "average of each customer's longest gap," not a population maximum. Day-gap metrics are capped at 30 days by the dataset's construction.

---

## Product & Basket Analysis

```dax
Reorder Rate (Product) =
DIVIDE(
    SUM(VW_3_product_performance[total_reorders]),
    SUM(VW_3_product_performance[total_orders])
)

Avg Cart Position =
DIVIDE(
    SUMX(VW_3_product_performance,
         VW_3_product_performance[avg_cart_position] * VW_3_product_performance[total_orders]),
    SUM(VW_3_product_performance[total_orders])
)

Reorder Rate (Filtered) =
VAR MinVolume = [Volume Range Value]
VAR CurrentVolume = SUM(VW_3_product_performance[total_orders])
RETURN
    IF(CurrentVolume >= MinVolume, [Reorder Rate (Product)], BLANK())

Product Rank by Volume =
RANKX(ALL(VW_3_product_performance),
      SUM(VW_3_product_performance[total_orders]), , DESC)
```

**Interview note:** `Reorder Rate (Filtered)` reads a What-If parameter on a disconnected table. The slicer only affects visuals that use this measure.

### Product pairs

```dax
Total Buying Frequency = SUM(VW_4_top_pairs[buying_freq])

Pair Rank = RANKX(ALL(VW_4_top_pairs), [Total Buying Frequency], , DESC)

% of Total Pair Frequency =
DIVIDE(
    SUM(VW_4_top_pairs[buying_freq]),
    CALCULATE(SUM(VW_4_top_pairs[buying_freq]), ALL(VW_4_top_pairs))
)
```

---

## Reorder Behavior

```dax
Reorder Rate (by Order Number) =
DIVIDE(
    SUM(VW_5_reorder_by_order_number[total_reorders]),
    SUM(VW_5_reorder_by_order_number[total_orders])
)

Reorder Rate at Order 1 =
CALCULATE([Reorder Rate (by Order Number)],
          VW_5_reorder_by_order_number[order_number] = 1)

Reorder Rate at Order 10+ =
CALCULATE([Reorder Rate (by Order Number)],
          VW_5_reorder_by_order_number[order_number] >= 10)
```

**Interview note:** Reorder rate at high order numbers rests on a shrinking customer base, so the page pairs the rate with an order-volume chart and caps the default range.

---

## Department & Aisle Performance

```dax
Reorder Rate (Dept) =
DIVIDE(
    SUM(VW_7_department_performance[total_reordered]),
    SUM(VW_7_department_performance[total_orders])
)

Reorder Rate (Aisle) =
DIVIDE(
    SUM(VW_6_aisle_performance[total_reordered]),
    SUM(VW_6_aisle_performance[total_orders])
)

Reorder Rate (Dept x Aisle) =
DIVIDE(
    SUM(VW_8_reorder_by_dept_and_aisles[total_reorder]),
    SUM(VW_8_reorder_by_dept_and_aisles[total_orders])
)

Avg Cart Position (Aisle) =
DIVIDE(
    SUMX(VW_6_aisle_performance,
         VW_6_aisle_performance[avg_cart_position] * VW_6_aisle_performance[total_orders]),
    SUM(VW_6_aisle_performance[total_orders])
)
```

---

## Time Trends

```dax
Total Orders (Day)  = SUM(VW_9_trend_by_day[total_orders])
Total Orders (Hour) = SUM(VW_10_trend_by_hour[total_orders])

Avg Basket Size (Day) =
DIVIDE(
    SUMX(VW_9_trend_by_day,
         VW_9_trend_by_day[avg_basket_size] * VW_9_trend_by_day[total_orders]),
    SUM(VW_9_trend_by_day[total_orders])
)

Peak Order Day =
CALCULATE(
    SELECTEDVALUE(VW_9_trend_by_day[day_name]),
    TOPN(1, VW_9_trend_by_day, [Total Orders (Day)], DESC)
)
```

**Interview note:** `day_name` is sorted by `order_dow` (Sort by Column) so charts don't default to alphabetical order. The `order_dow` mapping (Saturday = 0, Sunday = 1) is a community convention, not officially documented.

---

## Quick reference: measure patterns used

| Pattern | Example measure | Use case |
|---|---|---|
| Weighted average (`SUMX / SUM`) | `Avg Days Between Orders` | Re-aggregating pre-averaged columns |
| Ratio of sums (`SUM / SUM`) | `Reorder Rate (Product)` | Rebuilding rates correctly at any grain |
| Percent of total (`ALL()` denominator) | `% of Customers in Segment` | Share-of-whole KPIs |
| Parameter-driven filter | `Reorder Rate (Filtered)` | Interactive minimum-volume threshold |
| Ranking (`RANKX` / `TOPN`) | `Pair Rank`, `Peak Order Day` | Top-N tables and headline callouts |
