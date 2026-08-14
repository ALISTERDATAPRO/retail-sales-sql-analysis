# Retail Sales SQL Analysis Project

## 📌 Project Overview

This project analyses retail sales data using SQL to identify sales performance patterns, revenue trends, product performance, customer behaviour and regional performance.

The objective is to transform raw transactional data into structured business insights that can support performance monitoring and data-driven decision-making.

The analysis demonstrates how SQL can be used to extract, clean, aggregate and analyse business data while applying practical Key Performance Indicators (KPIs) commonly used in retail analytics.

---

## 🎯 Business Problem

Retail businesses generate substantial volumes of transactional data, but raw records do not provide decision-makers with a clear view of business performance. SQL analysis is required to convert transactional data into measurable performance indicators and actionable insights.

This project addresses key business questions around revenue, product performance, customer contribution, regional performance and sales trends:

- Which products and categories generate the highest revenue and sales volume?
- Which regions are performing strongly, and where are there opportunities for improvement?
- How do sales performance and revenue change over time?
- Which customers contribute the greatest share of revenue?
- Which areas of the business require further attention based on the analysed KPIs?

---

## 🎯 Objectives

The main objectives of this project were to:

- Prepare and validate the retail transaction data for analysis.
- Use SQL to analyse sales performance across products, categories, customers and regions.
- Calculate and evaluate key performance indicators (KPIs) used to measure revenue, sales volume and business performance.
- Identify high- and low-performing products, categories and regions.
- Analyse customer purchasing behaviour and contribution to overall revenue.
- Identify sales trends and patterns that could support business planning.
- Translate analytical findings into practical business insights and recommendations.
- Demonstrate practical SQL techniques used in real-world business analysis.

---

## Dataset Information

The dataset contains retail transaction records including:

| Column | Description |
|----------|-------------|
| Transaction ID | Unique identifier for each sale |
| Order Date | Date of purchase |
| Customer ID | Unique customer identifier |
| Product Name | Product sold |
| Category | Product category |
| Quantity | Number of units sold |
| Unit Price | Price per unit |
| Revenue | Total sale amount |
| Region | Sales region |
| Store | Store location |

---

## Tools Used

- SQL
- MySQL / PostgreSQL / SQL Server (adapt based on your database)
- Navicat (Database Management Tool)
- GitHub
- Microsoft Excel (optional for validation and reporting)

---

## SQL Skills Demonstrated

### Data Retrieval

```sql
SELECT *
FROM sales;
```

### Filtering Data

```sql
SELECT *
FROM sales
WHERE revenue > 1000;
```

### Aggregations

```sql
SELECT
    category,
    SUM(revenue) AS total_revenue
FROM sales
GROUP BY category;
```

### Sorting Results

```sql
SELECT
    product_name,
    revenue
FROM sales
ORDER BY revenue DESC;
```

### Grouping Data

```sql
SELECT
    region,
    COUNT(*) AS total_orders
FROM sales
GROUP BY region;
```

### Using HAVING

```sql
SELECT
    category,
    SUM(revenue) AS total_sales
FROM sales
GROUP BY category
HAVING SUM(revenue) > 50000;
```

### Joins

```sql
SELECT
    c.customer_name,
    s.revenue
FROM sales s
JOIN customers c
ON s.customer_id = c.customer_id;
```

---

## Key Performance Indicators (KPIs)

The following KPIs were calculated:

### Total Revenue

```sql
SELECT SUM(revenue) AS total_revenue
FROM sales;
```

### Average Order Value

```sql
SELECT AVG(revenue) AS average_order_value
FROM sales;
```

### Total Orders

```sql
SELECT COUNT(*) AS total_orders
FROM sales;
```

### Top Selling Products

```sql
SELECT
    product_name,
    SUM(quantity) AS units_sold
FROM sales
GROUP BY product_name
ORDER BY units_sold DESC;
```

### Revenue by Region

```sql
SELECT
    region,
    SUM(revenue) AS total_revenue
FROM sales
GROUP BY region;
```

---

## Analysis Performed

### 1. Product Performance Analysis

Analyzed product sales to identify:

- Best-selling products
- Lowest-performing products
- Highest revenue-generating products

### 2. Customer Analysis

Examined customer purchasing behavior to identify:

- High-value customers
- Repeat customers
- Customer contribution to revenue

### 3. Regional Analysis

Compared performance across different regions to determine:

- Highest revenue regions
- Lowest revenue regions
- Regional sales distribution

### 4. Sales Trend Analysis

Analyzed sales over time to identify:

- Monthly trends
- Seasonal patterns
- Revenue growth opportunities

---

## Key Insights

### Revenue Insights

- A small group of products generated the majority of total revenue.
- Certain categories consistently outperformed others.

### Customer Insights

- A limited number of customers contributed a significant percentage of sales.
- Repeat customers generated higher average revenue than one-time buyers.

### Regional Insights

- Some regions consistently outperformed others in both revenue and order volume.
- Opportunities exist to improve sales performance in lower-performing regions.

### Sales Trends

- Sales displayed seasonal fluctuations throughout the year.
- Peak sales periods highlighted opportunities for targeted marketing campaigns.

---

## Business Recommendations

Based on the analysis:

1. Increase inventory for top-selling products.
2. Develop promotional campaigns for underperforming categories.
3. Focus customer retention efforts on high-value customers.
4. Expand successful sales strategies to lower-performing regions.
5. Prepare inventory and staffing for peak sales periods.

---

## Project Outcome

This project demonstrates practical SQL skills used in real-world data analysis.

Key areas covered include:

- Data extraction
- Data cleaning
- Data aggregation
- KPI calculation
- Business intelligence reporting
- Insight generation
- Decision support analytics

The project highlights the ability to transform raw retail transaction data into actionable business insights using SQL.

---

## Skills Developed

- SQL Query Writing
- Data Cleaning
- Data Analysis
- Data Aggregation
- Business Intelligence
- KPI Reporting
- Problem Solving
- Analytical Thinking
- Retail Data Analysis
- Database Management

---

## Future Improvements

Potential enhancements include:

- Building an interactive Power BI dashboard.
- Creating automated SQL reports.
- Implementing advanced customer segmentation.
- Adding predictive sales forecasting.
- Integrating Excel and Power BI reporting.

---

## Author

**Alister**

Aspiring Data Analyst focused on developing practical skills in:

- SQL
- Excel
- Power BI
- Data Cleaning
- Business Analytics

GitHub Portfolio Project showcasing SQL-based retail sales analysis and business intelligence reporting.
