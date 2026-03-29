# Ecommerce digital analytics portfolio

<p align="center">
  <img width="374" height="374" alt="image" src="https://github.com/user-attachments/assets/f80d9421-4f43-418e-8738-876540ab9a58" />
</p>

## 📌 Project background
This project analyzes e-commerce user behavior and purchase performance using the Google Analytics 4 public sample dataset available in BigQuery. The goal of the analysis is to demonstrate how SQL and BigQuery can be used to evaluate sales performance, product and category contribution, acquisition effectiveness, and user progression through the purchase funnel.

The project was designed from the perspective of a Digital Analyst supporting marketing and ecommerce teams with data-driven insights. Insights and recommendations are provided in the following areas:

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

### 1️⃣ Sales performance overview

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

### 3️⃣ Campaign acquisition performance

This analysis was designed to evaluate how users acquired through different first user campaigns contributed to e-commerce performance in January 2021. The goal was not only to compare traffic volume, but also to assess the relative quality and value of users attributed to different acquisition sources. The query groups users by traffic_source.name, which in this dataset reflects the user’s first known acquisition campaign/source

### 🎯 What this analysis shows

- which acquisition sources generated the largest user and session volume,
- which sources contributed the most to transactions and revenue,
- whether high-traffic sources were also the most efficient,
- which sources generated the strongest revenue per user and per session.

📝SQL Query
 
```sql
WITH traffic_source AS (
  SELECT
  traffic_source.`name` AS first_user_campaign,
  COUNT(DISTINCT user_pseudo_id) as users,
  COUNT(DISTINCT CONCAT(user_pseudo_id, (select value.int_value from unnest(event_params) WHERE key = 'ga_session_id'))) as sessions,
  COUNT(DISTINCT ecommerce.transaction_id) AS transactions,
  COALESCE(SUM(CASE WHEN event_name = 'purchase' THEN event_value_in_usd END),0) AS revenue
FROM `bigquery-public-data.ga4_obfuscated_sample_ecommerce.events_*`
WHERE
   _table_suffix between '20210101' AND '20210131'
   GROUP BY 1)

   SELECT
   first_user_campaign,
   users,
   sessions,
   transactions,
   revenue,
   ROUND(sessions/SUM(sessions) OVER () *100,2) AS prc_of_total_sessions,
   ROUND(transactions/SUM(transactions) OVER () *100,2) AS prc_of_total_transactions,
   ROUND(revenue/SUM(revenue) OVER () *100,2) AS prc_of_total_revenue,
   ROUND(transactions/sessions*100,2) AS conversion_rate,
   revenue/sessions AS revenue_per_session,
   revenue/users AS revenue_per_user
   FROM traffic_source
   ORDER BY sessions DESC
```

🖼 Results Snapshot

<img width="1629" height="157" alt="image" src="https://github.com/user-attachments/assets/2449b50f-520d-410a-b71d-478d2efbb3c7" />

📊 Observation

The data shows that traffic volume and business value were not distributed in the same way across acquisition sources. (organic) was the largest source by scale.

This source was responsible for 34.75% of all sessions, 29.25% of all transactions, and 29.54% of all revenue, making it the strongest contributor in absolute terms.

Interesting result appears for (referral). Although it generated fewer sessions than organic, it delivered disproportionately strong business results:
This means that referral traffic accounted for only 17.11% of sessions, but generated 22.69% of transactions and 24.68% of revenue. Compared with the larger traffic sources, referral users were clearly more valuable and more likely to convert.

This analysis demonstrates that the biggest traffic source is not always the most valuable source.

### Month-over-Month Comparison

To complement the acquisition performance snapshot for January 2021, I also compared campaign-level results against the previous month. The purpose of this analysis was to understand whether changes in campaign performance were driven by shifts in traffic volume alone, or whether they also reflected weaker monetization and lower transaction output.

### 🎯 What this analysis shows
- how acquisition groups changed from December to January,
- whether January declines or improvements were driven by volume or efficiency,
- which campaign groups were most affected month over month,
- how traffic, transactions, and revenue moved relative to one another.

📝SQL Query
 
```sql
WITH traffic_source_january AS (
  SELECT
  traffic_source.`name` AS first_user_campaign,
  COUNT(DISTINCT user_pseudo_id) AS users,
  COUNT(DISTINCT CONCAT(user_pseudo_id, (select value.int_value from unnest(event_params) WHERE key = 'ga_session_id'))) as sessions,
  COUNT(DISTINCT ecommerce.transaction_id) AS transactions,
  SUM(CASE WHEN event_name = 'purchase' THEN event_value_in_usd END) AS revenue
FROM `bigquery-public-data.ga4_obfuscated_sample_ecommerce.events_*`
WHERE
   _table_suffix between '20210101' AND '20210131'
   GROUP BY 1),

traffic_source_december AS (
  SELECT
  traffic_source.`name` AS first_user_campaign,
  COUNT(DISTINCT user_pseudo_id) AS users,
  COUNT(DISTINCT CONCAT(user_pseudo_id, (select value.int_value from unnest(event_params) WHERE key = 'ga_session_id'))) as sessions,
  COUNT(DISTINCT ecommerce.transaction_id) AS transactions,
  SUM(CASE WHEN event_name = 'purchase' THEN event_value_in_usd END) AS revenue
FROM `bigquery-public-data.ga4_obfuscated_sample_ecommerce.events_*`
WHERE
   _table_suffix between '20201201' AND '20201231'
   GROUP BY 1)

SELECT
  j.first_user_campaign,
  j.users as users_january,
  d.users as users_december,
  j.users - d.users as users_difference,
  ROUND((j.users - d.users)/ d.users*100,2) as pct_change_users,
  j.sessions as sessions_january,
  d.sessions as sessions_december,
  j.sessions - d.sessions as sessions_difference,
  ROUND((j.sessions - d.sessions)/d.sessions*100,2) as pct_change_sessions,
  j.transactions as transactions_january,
  d.transactions as transactions_december,
  j.transactions - d.transactions as transactions_difference,
  ROUND((j.transactions - d.transactions)/d.transactions*100,2) as pct_change_transactions,
  j.revenue as revenue_january,
  d.revenue as revenue_december,
  j.revenue - d.revenue as revenue_difference,
  ROUND((j.revenue - d.revenue)/d.revenue*100,2) as pct_change_revenue
FROM traffic_source_january as j
LEFT JOIN traffic_source_december as d
ON j.first_user_campaign = d.first_user_campaign
   ORDER BY j.users DESC
```

🖼 Results Snapshot

<img width="2672" height="169" alt="image" src="https://github.com/user-attachments/assets/a2214cb8-6c6b-4040-b744-13a04c709faf" />

📊 Observation

The results show a broad month-over-month decline across all campaign groups. Every listed acquisition source recorded lower performance in January 2021 than in December 2020, both in terms of traffic volume and revenue contribution.

This suggests that the January slowdown cannot be explained by lower traffic alone. The drop in commercial results was disproportionately stronger than the decline in users or sessions, which may indicate weaker purchase intent, lower conversion efficiency, seasonality effects, or changes in traffic quality.

A particularly important takeaway is that all major acquisition groups moved in the same direction at the same time. This points more strongly to a broader commercial or seasonal effect than to an isolated issue with one specific source.

### 4️⃣ Funnel analysis

This analysis was created to compare how users from different acquisition groups progressed through key stages of the e-commerce journey in January 2021.

### 🎯 What this analysis shows

- how many users from each acquisition group reached each funnel stage,
- which campaign groups generated the strongest progression from browsing to purchase,
- where the biggest drop-offs occurred,
- which sources delivered higher-quality traffic from a behavioral perspective.

📝SQL Query
 
```sql
WITH
  event_count AS (
    SELECT
      traffic_source.name AS first_user_campaign,
      COUNT(DISTINCT CASE WHEN event_name = 'page_view' THEN user_pseudo_id END)
        AS page_view,
      COUNT(DISTINCT CASE WHEN event_name = 'view_item' THEN user_pseudo_id END)
        AS view_item,
      COUNT(
        DISTINCT CASE WHEN event_name = 'add_to_cart' THEN user_pseudo_id END)
        AS add_to_cart,
      COUNT(DISTINCT CASE WHEN event_name = 'purchase' THEN user_pseudo_id END)
        AS purchase
    FROM `bigquery-public-data.ga4_obfuscated_sample_ecommerce.events_*`
    WHERE _table_suffix BETWEEN '20210101' AND '20210131'
    GROUP BY 1
  )
SELECT
  first_user_campaign,
  page_view,
  view_item,
  ROUND(view_item / page_view * 100, 2) AS page_view_to_view_item_rate,
  add_to_cart,
  ROUND(add_to_cart / view_item * 100, 2) AS view_item_to_add_to_cart_rate,
  purchase,
  ROUND(purchase / add_to_cart * 100, 2) AS add_to_cart_to_purchase_rate,
  ROUND(purchase / page_view * 100, 2) AS page_view_to_purchase_rate
FROM event_count
ORDER BY purchase DESC
```

🖼 Results Snapshot 

<img width="1925" height="192" alt="image" src="https://github.com/user-attachments/assets/df122c77-a150-4f0c-9383-4b8d8dad4207" />

📊 Observation

The largest traffic groups also generated the highest number of purchases in absolute terms. (organic). However, funnel efficiency varied meaningfully across campaign groups. At the top of the funnel, (referral) showed the strongest transition from product browsing to purchase intent among the major sources

Compared with other major traffic groups, this suggests that referral users were more engaged and more likely to convert after entering the product discovery process.

 Referral traffic appear more efficient than organic in moving users through the funnel, which suggests that higher-quality traffic can outperform larger traffic sources in terms of conversion behavior.
