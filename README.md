# E-Commerce Business Performance Analytics

An end-to-end e-commerce analytics project focused on transforming raw transactional data into meaningful business insights using SQL, Excel, Power Query, Power BI, and DAX.
The project analyzes sales performance, customer behaviour, product trends, delivery operations, payment methods, and customer satisfaction through interactive dashboards and data-driven recommendations.

# Project Overview

This project demonstrates a complete data analytics workflow, from data exploration and preparation to business analysis and dashboard development.
The objective is to understand business performance, identify operational challenges, and provide actionable recommendations to support better decision-making.

# Business Objectives

- Analyze overall sales and revenue performance.
- Identify high-performing product categories and regional markets.
- Understand customer purchasing behaviour and retention.
- Evaluate seller and product performance.
- Analyze delivery efficiency and late-delivery patterns.
- Understand payment preferences and customer satisfaction.
- Translate analytical findings into practical business recommendations.

# Tools & Technologies

| Tool | Purpose |
| MySQL | Data profiling, cleaning, querying, and business analysis |
| Microsoft Excel | Data inspection and supporting analysis |
| Power Query | Data transformation and preprocessing |
| Power BI | Interactive dashboard development |
| DAX | KPI creation and analytical calculations |
| GitHub | Project documentation and portfolio presentation |

# Project Workflow
The project followed an end-to-end analytics process:

1. Data collection and understanding
2. SQL data profiling and quality assessment
3. Data cleaning and preparation
4. Exploratory and business analysis using SQL
5. Data transformation using Power Query
6. Data modelling and relationship creation
7. DAX measure development
8. Interactive dashboard development
9. Business insights and recommendations
10. Final project documentation

# Dashboards
The project contains six interactive Power BI dashboards.

# 1. Executive Overview
Provides a high-level overview of business performance, including sales, orders, customers, sellers, delivery performance, and leading product categories.

# 2. Sales & Revenue Analytics
Analyzes sales trends, revenue performance, average order value, freight contribution, and major sales drivers.

# 3. Customer Analytics
Explores customer acquisition, repeat purchasing, customer spending, lifetime value, and customer segmentation.

# 4. Product & Sales Analytics
Identifies high-performing product categories, sales contribution, product trends, and seller performance.

# 5. Delivery & Operations
Evaluates delivery time, on-time delivery performance, late deliveries, freight costs, and operational efficiency.

# 6. Payments, Reviews & Insights
Analyzes payment methods, payment value, review scores, customer satisfaction, and feedback patterns.


# Key Business Findings
The analysis highlighted several important business patterns:

- The business generated approximately 13.6 million in product sales across around 98.7K orders.
- São Paulo emerged as the leading regional sales market.
- The customer base included approximately 96.1K unique customers, with a relatively small repeat-customer segment.
- Health & Beauty, Watches & Gifts, and other leading categories contributed significantly to sales.
- Average delivery time was approximately 12 days, with an on-time delivery rate of 91.9%.
- Credit cards were the leading payment method by payment value.
- Customer reviews showed an average score of approximately 4.1 out of 5.

# Business Recommendations
Based on the analytical findings, the following recommendations were identified:

- Improve customer retention through loyalty programmes and personalized promotions.
- Focus on high-performing regional markets and product categories.
- Optimize inventory planning for popular products.
- Improve delivery coordination and reduce late shipments.
- Investigate negative customer reviews and recurring service issues.
- Maintain support for popular payment methods and improve payment experience.

# SQL Analysis
SQL was used for data profiling, data quality checks, and business analysis.

# Example 1: Monthly Sales Analysis

SELECT
    DATE_FORMAT(o.purchase_timestamp, '%Y-%m') AS year_month,
    ROUND(SUM(oi.price), 2) AS total_sales
FROM Orders_Data o
JOIN Order_Items_Data oi
    ON o.order_id = oi.order_id
GROUP BY
    DATE_FORMAT(o.purchase_timestamp, '%Y-%m')
ORDER BY
    year_month;

# Example 2: Top Product Categories by Sales

SELECT
    p.product_category,
    ROUND(SUM(oi.price), 2) AS total_sales
FROM Order_Items_Data oi
JOIN Products_Data p
    ON oi.product_id = p.product_id
GROUP BY
    p.product_category
ORDER BY
    total_sales DESC
LIMIT 10;

# Example 3: Customer Order Frequency

SELECT
    c.customer_unique_id,
    COUNT(DISTINCT o.order_id) AS total_orders
FROM Customers_Data c
JOIN Orders_Data o
    ON c.customer_id = o.customer_id
GROUP BY
    c.customer_unique_id
HAVING
    COUNT(DISTINCT o.order_id) > 1
ORDER BY
    total_orders DESC;


# DAX Measures
DAX was used to create business KPIs and analytical measures in Power BI.

# Total Sales

Total_Sales =
SUM(Order_Items_Data[price])

# Total Orders

Total_orders =
DISTINCTCOUNT(Order_Items_Data[order_id])

# Average Order Value

Avg_Order_Value =
DIVIDE(
    [Total_Sales],
    [Total_orders]
)

# Unique Customers

Unique_Customers =
DISTINCTCOUNT(
    Customers_Data[customer_unique_id]
)

# Average Review Score

Average_Review_Score =
AVERAGE(
    Order_Reviews_Data[review_score]
)

# Positive Review Rate

Positive_Reviews =
CALCULATE(
    COUNTROWS(Order_Reviews_Data),
    Order_Reviews_Data[review_score] >= 4
)

Positive_Review_Rate =
DIVIDE(
    [Positive_Reviews],
    COUNTROWS(Order_Reviews_Data),
    0
)


# Data Model

The project uses a relational data model connecting orders, customers, products, sellers, payments, reviews, and date information.
The model supports cross-functional analysis while maintaining appropriate relationships between transactional and descriptive tables.

# Project Files

- **Power BI Dashboard:** Interactive `.pbix` report
- **SQL Scripts:** Data profiling, cleaning, and business analysis queries
- **Dashboard Screenshots:** Visual previews of all six dashboards
- **Project Report:** Detailed documentation of methodology and findings
- **Data Model:** Relationship and schema documentation


# Dataset Source

This project uses the **Brazilian E-Commerce Public Dataset by Olist**, containing approximately 100,000 orders from 2016 to 2018.
Dataset source: [Kaggle — Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
The original dataset is not included in this repository. Please download it from the source above.

# Conclusion
This project demonstrates the practical application of SQL, Power Query, Power BI, and DAX in solving business-oriented analytical problems.
By combining data preparation, modelling, analysis, and visualization, the project converts raw e-commerce data into actionable insights that can support sales planning, customer retention, operational improvement, and data-driven decision-making.

**Data Analytics Portfolio Project**
