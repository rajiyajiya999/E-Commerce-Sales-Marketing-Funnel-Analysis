# E-Commerce Sales & Marketing Funnel Analysis

An end-to-end data analytics project on the Olist Brazilian e-commerce dataset from Kaggle.
I loaded the raw data into PostgreSQL, checked it for quality issues, built a data model,
answered business questions with SQL, and made dashboards in Power BI.

## Questions I wanted to answer

- Which states, cities and categories bring the most orders and revenue?
- How long do deliveries take, and how many are late?
- Do late deliveries lead to lower review scores?
- Which payment methods do customers use most?
- How many marketing leads (MQLs) become sellers, and which lead sources work best?

## Dataset

Two public Kaggle datasets from Olist:

- **E-commerce data:** customers, orders, order items, products, sellers, payments, reviews
- **Marketing funnel data:** marketing qualified leads (MQLs) and closed deals

Details and links are in `02_data_sources/`.

## Project steps

| Folder | What it contains |
|---|---|
| `01_project_overview` | Business context |
| `02_data_sources` | Dataset details |
| `03_ddl_table_creation` | SQL to create the tables |
| `04_dml_data_load` | SQL to load the CSV files |
| `05_data_validation` | Data quality checks (nulls, duplicates, missing keys, wrong dates) |
| `06_star_schema` | Data model documentation |
| `07_Analytical_insights` | SQL queries for each business question |
| `08_power_bi_dashboard` | Power BI file link and screenshots |

## Data model

**E-commerce:** I used a star schema with `order_items` as the fact table (one row per item sold)
and customers, products, sellers, orders, payments and reviews as dimensions.

**Marketing:** I did not use a star schema here. The data has just two stages, leads and closed deals,
joined on `mql_id`, so a simple funnel model was enough.

## Key findings

<!-- Fill in with your own numbers after running the queries -->
- Average delivery time: __ days, and __% of orders were delivered late
- Late orders got an average review of __ vs __ for on-time orders
- Top revenue category: __
- __% of payments were made by credit card
- MQL to closed deal conversion: __%, with __ as the best lead source

## Dashboards

**E-commerce dashboard** (5 pages: Summary, Orders, Customers, Sellers, Categories)

![E-Commerce Dashboard - Summary](08_power_bi_dashboard/screenshots/ecommerce/Summary.png)

[All e-commerce screenshots](08_power_bi_dashboard/screenshots/ecommerce/)

**Marketing funnel dashboard:** [screenshot](08_power_bi_dashboard/screenshots/marketing/)

The .pbix file link is in `08_power_bi_dashboard/`.

## Tools

PostgreSQL, SQL (joins, CTEs, CASE, aggregations), Power BI, DAX

## What I learned

- Checking data quality before analysis saves a lot of wrong results later
- `customer_id` in Olist changes with every order, so `customer_unique_id` must be used to count real customers
- Joining tables with one-to-many relationships can double count values if you are not careful
- A star schema is useful for transaction data, but not every dataset needs one
