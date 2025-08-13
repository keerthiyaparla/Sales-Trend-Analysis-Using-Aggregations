# 📊 Sales Trend Analysis Using Aggregations (SQL Server)

## 📌 Objective
Analyze **monthly revenue** and **order volume** from the `online_sales` dataset to identify trends, seasonal patterns, and business growth opportunities.

---

## 📂 Dataset
**Table:** `online_sales`  

| Column       | Description |
|--------------|-------------|
| `order_id`   | Unique ID for each order |
| `order_date` | Date when the order was placed |
| `amount`     | Revenue from the order |
| `product_id` | Product identifier |

---

## 🖥 SQL Query
```sql
-- Sales Trend Analysis: Monthly Revenue & Order Volume (SQL Server)
SELECT 
    YEAR(order_date) AS order_year,
    MONTH(order_date) AS order_month,
    SUM(amount) AS total_revenue,
    COUNT(DISTINCT order_id) AS total_orders
FROM online_sales
GROUP BY 
    YEAR(order_date),
    MONTH(order_date)
ORDER BY 
    order_year,
    order_month;
