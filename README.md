# Ecommerce digital analytics portfolio

<img width="374" height="374" alt="image" src="https://github.com/user-attachments/assets/f80d9421-4f43-418e-8738-876540ab9a58" />

## 📌 Project background
This project analyzes e-commerce user behavior and purchase performance using the Google Analytics 4 public sample dataset available in BigQuery. The goal of the analysis is to demonstrate how SQL and BigQuery can be used to evaluate sales performance, product and category contribution, acquisition effectiveness, and user progression through the purchase funnel.

The project was designed from the perspective of a Digital Analyst supporting marketing teams with data-driven insights. Insights and recommendations are provided in the following areas:

- Sales performance overview
- Product and category performance
- Acquisition and campaign effectiveness
- Purchase funnel analysis

## Data Structure & initial checks

The analysis is based on the bigquery-public-data.ga4_obfuscated_sample_ecommerce.events_* dataset Link: [https://developers.google.com/analytics/bigquery/web-ecommerce-demo-dataset?hl=en](https://support.google.com/analytics/answer/7029846?hl=en#event&user&device&geo&app_info&collected_traffic_source&traffic_source&stream&ecommerce&items&zippy=%2Cgeo%2Cevent%2Cuser%2Cdevice%2Capp-info%2Ccollected-traffic-source%2Ctraffic-source%2Cstream-and-platform%2Cecommerce%2Citems)
This dataset contains GA4 event-level data from a sample e-commerce property and includes information about users, sessions, transactions, revenue, traffic sources, and purchased items.

### Main analytical components used in this project:
- Event-level data - used for sales, funnel, and campaign analysis
- Nested event_params fields - used to identify session-level behavior such as ga_session_id
- Nested items array - used for product and category performance analysis
- Traffic source fields - used to analyze user acquisition and campaign-level differences

### Initial checks focused on
- validating purchase-related records,
- handling undefined or empty categories,
- extracting session identifiers from event parameters,
- checking field consistency for transaction and revenue analysis.

## Executive summary

This project shows how BigQuery and SQL can be used to answer key e-commerce business questions using GA4 export data. The analysis identified which categories drive the largest share of revenue, which acquisition campaigns generate the most valuable users, and how efficiently users move through key stages of the purchase funnel.

## Insights deep dive

### 1️⃣ Sales performance vverview

This analysis was designed to evaluate daily purchase performance in January 2021. The goal was to build a simple daily sales view combining four core e-commerce KPIs: number of purchasing users, number of transactions, daily revenue, and average order value (AOV).

### 🎯 What this analysis shows

- how many users completed a purchase on each day,
- how many transactions were recorded,
- how much revenue was generated daily,
- what the average order value looked like across the month,
- which days performed above or below the monthly average revenue benchmark.

📝SQL Query
 
```sql
WITH daily_sales AS (
SELECT
  event_date,
  count(distinct user_pseudo_id) as users,
  COUNT(DISTINCT ecommerce.transaction_id) AS transactions,
  ROUND(SUM(event_value_in_usd), 2) AS revenue
FROM `bigquery-public-data.ga4_obfuscated_sample_ecommerce.events_*`
WHERE
  event_name = 'purchase'
  AND _table_suffix between '20210101' AND '20210131'
GROUP BY
  event_date)

SELECT
  event_date as date,
  users,
  transactions,
  revenue,
  ROUND(revenue/transactions,2) as AOV,
  CASE
    WHEN revenue > AVG(revenue) OVER() THEN 'above_daily_average_revenue'
    WHEN revenue < AVG(revenue) OVER() THEN 'below_daily_average_revenue'
  END AS revenue_vs_average
FROM daily_sales
order by event_date
```

🖼 Results Snapshot

<img width="953" height="853" alt="image" src="https://github.com/user-attachments/assets/0a533723-b9c6-4f33-952c-6372731f1751" />

📊 Observation

This suggests that revenue growth in the analyzed period was driven mainly by a sharp increase in transaction volume in the second half of the month, rather than by a major increase in basket size alone. AOV remained relatively stable for most of the month, usually ranging between $48 and $82, which indicates that the biggest changes in revenue were more closely related to transaction count than to sudden shifts in order value. 

The final day in the dataset, 2021-01-31, returns only 1 transaction and NULL revenue/AOV values, which suggests an incomplete or inconsistent purchase record in the sample data. Because this is a public GA4 sample dataset, such anomalies should be treated as data limitations rather than business conclusions

### 2️⃣ Category and product performance

This analysis was created to identify which product categories generated the highest share of revenue in January 2021.

### 🎯 What this analysis shows
- which product categories generated the highest revenue,
- how concentrated revenue was across the product catalog,
- which categories had a marginal contribution to total sales,
- whether category naming quality may affect reporting consistency.

📝SQL Query
 
```sql
  WITH category_revenue AS (
  SELECT
    CASE
      WHEN items.item_category = '' THEN 'Undefined'
      ELSE items.item_category
      END as item_category,
    ROUND(SUM(items.price_in_usd * items.quantity), 2) AS purchases_value,
FROM `bigquery-public-data.ga4_obfuscated_sample_ecommerce.events_*`,
UNNEST (items) AS items
WHERE
   _table_suffix between '20210101' AND '20210131'
   AND event_name = 'purchase'
   GROUP BY item_category)

SELECT
item_category,
purchases_value,
ROUND(purchases_value/SUM(purchases_value) OVER()*100,2) || '%'AS category_revenue_share
FROM category_revenue
ORDER BY purchases_value DESC
```

🖼 Results Snapshot

<img width="582" height="587" alt="image" src="https://github.com/user-attachments/assets/121fd6d5-fbac-4359-bd08-e6c0ab12e91a" />

📊 Observation

Revenue was highly concentrated in one category. Apparel generated 29,692 USD which accounted for 51.81% of total category revenue. This means a single category, making it the dominant commercial driver. The remaining revenue was distributed across many smaller categories. Several categories generated only a very small share of revenue, such as Electronics Accessories (0.28%) and Fun (0.04%). This could indicate either niche demand or categories with limited commercial significance in the analyzed period.

### Product Performance

To extend the category-level analysis, I also examined the best-performing products within each category. The goal of this step was to identify which individual products were responsible for the largest share of category revenue and to assess whether category performance was broadly distributed or concentrated around a small number of top items.
The query aggregates item-level purchase data by item_category and item_name, then calculates:

### What this analysis shows
- which products are the main revenue drivers within each category,
- whether category performance is diversified or concentrated,
- which products combine high sales value with strong transaction volume,
- where a single product dominates category revenue.

📝SQL Query
 
```sql
WITH product_sales as (
   SELECT
      CASE
      WHEN items.item_category = '' THEN 'Undefined'
      ELSE items.item_category,
     items.item_name,
     SUM(items.price_in_usd * items.quantity) AS value_of_sales,
     SUM(items.quantity) AS units_sold,
     COUNT(DISTINCT ecommerce.transaction_id) AS transaction_count
FROM `bigquery-public-data.ga4_obfuscated_sample_ecommerce.events_*`,
UNNEST(items) AS items
WHERE
   _table_suffix between '20210101' AND '20210130'
   AND event_name = 'purchase'
   AND items.item_category IS NOT NULL
   AND items.item_category != '(not set)'
   AND items.item_name IS NOT NULL
GROUP BY 1, 2
),

ranked_products AS (
SELECT
     item_category,
     item_name,
     units_sold,
     transaction_count,
     value_of_sales,
     SUM(value_of_sales) OVER (PARTITION BY item_category) AS total_sales_value_of_category,
     ROUND((value_of_sales/SUM(value_of_sales) OVER (PARTITION BY item_category))*100,2) AS percent_of_category_sale,
     DENSE_RANK() OVER (PARTITION BY item_category ORDER BY value_of_sales DESC) AS item_rank
     FROM product_sales
)

SELECT * FROM ranked_products
WHERE item_rank <= 5
ORDER BY item_category, item_rank
```

🖼 Results Snapshot

<img width="1307" height="937" alt="image" src="https://github.com/user-attachments/assets/453851e1-3efb-462d-9d0a-722bb9be3589" />

📊 Observation

The results show that category performance was often driven by a relatively small number of products, although the level of concentration differed significantly between categories.

This indicates that some categories were effectively built around a single high-performing SKU, while others had a much broader revenue base.

The analysis also highlights an important distinction between units sold and revenue generated. Some products sold many units but contributed relatively modest revenue, especially in low-priced categories such as Office or Writing Instruments. 

From a business perspective, the results suggest that some categories may benefit from protecting and scaling a few standout products, while others may require broader assortment optimization if revenue is too concentrated in one item.
