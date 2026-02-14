# Advanced-data-analytics-SQL-project
# Advanced SQL Analytics on Sales Data

This repository showcases advanced SQL analysis on top of a star-schema sales data warehouse. Using the Gold layer (fact_sales, dim_customers, dim_products), I explore trends over time, cumulative growth, product performance, category contribution, and customer and product segmentation. The focus is on using SQL window functions and aggregations to answer real business questions.

---

## Project Overview

The data comes from a SQL data warehouse I built from CRM and ERP CSV files using a Medallion architecture (Bronze → Silver → Gold). After modeling the data into a sales fact table and supporting dimensions, I performed a series of analytical queries directly in SQL to:

- Track monthly and yearly sales performance  
- Analyze cumulative revenue and moving averages  
- Evaluate product performance versus its own history  
- Understand which categories drive overall revenue  
- Segment products into price bands  
- Segment customers into VIP, Regular, and New groups  

The goal is to demonstrate how much insight can be extracted before any machine learning, using only well‑designed SQL.

---

## Key Analyses

### 1. Sales Trends Over Time

I aggregate sales at a year‑month level to monitor how the business evolves. For each month, I compute total sales, number of distinct customers, and total quantity sold. This provides the base for time‑series charts and seasonality analysis and helps distinguish growth driven by more customers versus higher purchasing intensity.

### 2. Cumulative and Moving‑Average Analysis

To understand long‑term performance, I summarize sales by year and use window functions to calculate a running total of revenue and a moving average of yearly sales. The running total shows how revenue compounds over time, while the moving average smooths noisy year‑to‑year changes and reveals structural trends that are easier to interpret in dashboards.

### 3. Product‑Level Performance Evaluation

At the product level, I compare each product’s annual sales to its own historical average and to the previous year using `AVG()` and `LAG()` window functions. This makes it possible to classify yearly performance as “Above Avg” or “Below Avg” and detect “Increase”, “Decrease”, or “No change” relative to last year. The result is a simple but powerful view for spotting consistently strong products and those whose performance is deteriorating.

### 4. Category Contribution (Part‑to‑Whole)

I calculate total revenue by product category and the percentage of overall sales each category contributes. This part‑to‑whole analysis supports Pareto‑style insights (for example, identifying the few categories that account for the majority of revenue) and informs assortment, pricing, and marketing decisions.

### 5. Product Segmentation by Price Band

Using price from `dim_products`, I segment products into cost ranges such as “Below 100”, “100–500”, “500–1000”, and “Above 1000”. Counting how many products fall into each band reveals whether the catalog is dominated by low‑priced, mid‑range, or premium items and sets up further analysis on revenue and margin by price band.

### 6. Customer Segmentation: VIP, Regular, New

Finally, I group customers by total spending and relationship length (lifespan in months). Customers with at least 12 months of history and high total spending are labeled **VIP**, long‑term but moderate‑spend customers are **Regular**, and shorter‑lifespan customers are **New**. This simple segmentation turns raw transaction history into actionable groups for retention, targeting, and lifetime value analysis.

---

## Repository Structure

```text
.
├── README.md                    # Project documentation (this file)
├── sql
│   └── advanced_analytics.sql   # All SQL queries used in the analyses
└── images
    ├── trends_monthly.png           # Monthly trends query/result
    ├── cumulative_yearly.png        # Cumulative and moving-average analysis
    ├── product_performance.png      # Product performance vs avg and PY
    ├── category_contribution.png    # Category share of total sales
    ├── product_segments.png         # Products by price band
    └── customer_segments.png        # Customer segmentation output
