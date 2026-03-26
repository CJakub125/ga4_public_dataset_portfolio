# Ecommerce digital analytics portfolio
This project analyzes e-commerce user behavior and purchase performance using the Google Analytics 4 public sample dataset available in BigQuery.

## Project Background
This project analyzes e-commerce user behavior and purchase performance using the Google Analytics 4 public sample dataset available in BigQuery. The goal of the analysis is to demonstrate how SQL and BigQuery can be used to evaluate sales performance, product and category contribution, acquisition effectiveness, and user progression through the purchase funnel.

The project was designed from the perspective of a Digital Analyst supporting marketing teams with data-driven insights. Insights and recommendations are provided in the following areas:
-Sales performance overview
-Product and category performance
-Acquisition and campaign effectiveness
-Purchase funnel analysis

## Data Structure & Initial Checks

The analysis is based on the bigquery-public-data.ga4_obfuscated_sample_ecommerce.events_* dataset Link: https://developers.google.com/analytics/bigquery/web-ecommerce-demo-dataset?hl=en
This dataset contains GA4 event-level data from a sample e-commerce property and includes information about users, sessions, transactions, revenue, traffic sources, and purchased items.

### Main analytical components used in this project:
- Event-level data — used for sales, funnel, and campaign analysis
- Nested event_params fields — used to identify session-level behavior such as ga_session_id
- Nested items array — used for product and category performance analysis
- Traffic source fields — used to analyze user acquisition and campaign-level differences

### Initial checks focused on
- validating purchase-related records,
- handling undefined or empty categories,
- extracting session identifiers from event parameters,
- checking field consistency for transaction and revenue analysis.

