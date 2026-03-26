# Ecommerce digital analytics portfolio

<img width="374" height="374" alt="image" src="https://github.com/user-attachments/assets/f80d9421-4f43-418e-8738-876540ab9a58" />

## 📌 Project Background
This project analyzes e-commerce user behavior and purchase performance using the Google Analytics 4 public sample dataset available in BigQuery. The goal of the analysis is to demonstrate how SQL and BigQuery can be used to evaluate sales performance, product and category contribution, acquisition effectiveness, and user progression through the purchase funnel.

The project was designed from the perspective of a Digital Analyst supporting marketing teams with data-driven insights. Insights and recommendations are provided in the following areas:

- Sales performance overview
- Product and category performance
- Acquisition and campaign effectiveness
- Purchase funnel analysis

## Data Structure & Initial Checks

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

## Executive Summary

This project shows how BigQuery and SQL can be used to answer key e-commerce business questions using GA4 export data. The analysis identified which categories drive the largest share of revenue, which acquisition campaigns generate the most valuable users, and how efficiently users move through key stages of the purchase funnel.

## Insights Deep Dive

### Sales Performance Overview

This analysis was designed to evaluate daily purchase performance in January 2021. The goal was to build a simple daily sales view combining four core e-commerce KPIs: number of purchasing users, number of transactions, daily revenue, and average order value (AOV).

### What this analysis shows

- how many users completed a purchase on each day,
- how many transactions were recorded,
- how much revenue was generated daily,
- what the average order value looked like across the month,
- which days performed above or below the monthly average revenue benchmark.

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

