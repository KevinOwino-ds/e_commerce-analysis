# E-Commerce Data Science Project

## Project Overview

This project focuses on analyzing e-commerce business data to generate insights into customer purchasing behaviour, website performance, product sales, marketing effectiveness, and overall business performance.

Using six interconnected datasets, the project investigates how customers interact with the website, how browsing activities translate into purchases, which products generate revenue, and how refunds affect business performance.

The objective is to transform raw transactional and website activity data into meaningful business insights that can support data-driven decision-making and improve e-commerce operations.

## Business Objectives

The analysis aims to address the following business questions:

- **Customer Behaviour:** How do customers interact with the website, and what patterns can be identified in their purchasing behaviour?
- **Website Conversion:** What proportion of website sessions result in purchases?
- **Marketing Performance:** Which marketing channels and campaigns attract the most website traffic and generate purchases?
- **Customer Retention:** How do repeat customers behave compared to first-time customers?
- **Product Performance:** Which products generate the highest sales and revenue?
- **Revenue Analysis:** How does revenue vary across products and orders?
- **Refund Analysis:** What proportion of purchased items are refunded, and how do refunds affect revenue?
- **Purchase Journey:** How do customers move from website sessions and pageviews to completed orders?

## Datasets

The project uses six CSV datasets:

| Dataset | Description |
|---|---|
| `orders_mav.csv` | Contains customer order information and transaction details. |
| `website_sessions.csv` | Contains website session information, including traffic sources, campaigns, devices, and repeat-session indicators. |
| `website_pageviews.csv` | Records website pages viewed during customer sessions. |
| `products.csv` | Contains product information. |
| `order_items.csv` | Contains individual products purchased within each order. |
| `order_item_refunds.csv` | Records refunded items and associated refund information. |

## Tools and Technologies

The following tools and libraries are used throughout the project:

- **Python:** Data processing and analysis.
- **Pandas:** Data manipulation, cleaning, and transformation.
- **NumPy:** Numerical operations and calculations.
- **Matplotlib:** Data visualization.
- **Seaborn:** Statistical data visualization.
- **Jupyter Notebook:** Interactive analysis and documentation.

## Project Workflow

The project follows a structured data analytics workflow:

### 1. Data Loading and Inspection
- Imported the six CSV datasets into Python.
- Examined dataset structures, dimensions, and column names.
- Inspected data types and identified potential data quality issues.

### 2. Data Cleaning and Preparation
- Identified and assessed missing values.
- Checked for duplicate records.
- Standardized column formats and data types.
- Converted `created_at` columns across all datasets into datetime format.
- Prepared datasets for further analysis and integration.

### 3. Data Integration
The datasets are interconnected through common identifiers:

| Relationship | Common Key |
|---|---|
| Orders and website sessions | `website_session_id` |
| Orders and website pageviews | `website_session_id` |
| Orders and order items | `order_id` |
| Order items and products | `product_id` |
| Order items and refunds | `order_item_id` |

These relationships allow website activity to be connected with customer purchases, product information, and refund transactions.

### 4. Exploratory Data Analysis (EDA)
- Analyzed customer purchasing patterns.
- Examined website traffic and session behaviour.
- Investigated marketing channel performance.
- Evaluated product sales and revenue distribution.
- Explored order and refund trends.

### 5. Business Insights and Recommendations
The final stage focuses on translating analytical findings into actionable business recommendations related to customer conversion, marketing effectiveness, product performance, and revenue optimization.

## Key Areas of Analysis

The project focuses on five major analytical areas:

1. **Website Performance:** Understanding website traffic, pageviews, and session-to-order conversion.
2. **Marketing Analytics:** Evaluating traffic sources, campaigns, and their contribution to purchases.
3. **Customer Analytics:** Identifying repeat purchasing behaviour and customer engagement patterns.
4. **Product and Revenue Analytics:** Evaluating product performance, order values, and revenue contribution.
5. **Refund Analytics:** Understanding refund patterns and their financial implications.

## Expected Deliverables

- Cleaned and prepared datasets.
- Reproducible Python analysis notebooks.
- Exploratory data analysis and statistical visualizations.
- Business performance insights.
- Data-driven recommendations.

## Project Status

The project involves data preparation, integration, exploratory analysis, and business insight development.

## Repository Structure

```text
ecommerce-data-analytics/
│
├── data/
│   ├── orders_mav.csv
│   ├── website_sessions.csv
│   ├── website_pageviews.csv
│   ├── products.csv
│   ├── order_items.csv
│   └── order_item_refunds.csv
│
├── notebooks/
│   └── ecommerce_analysis.ipynb
│
├── visualizations/
│
└── README.md
```

## Conclusion

This project demonstrates the application of data analytics techniques to real-world e-commerce business problems. By integrating website activity, customer orders, product information, and refund records, the analysis aims to provide a comprehensive understanding of the customer purchasing journey and the factors influencing business performance.

The ultimate goal is to turn raw business data into actionable insights that support better marketing decisions, improved customer experiences, and increased business profitability.

---

**Tools:** Python | Pandas | NumPy | Matplotlib | Seaborn | Jupyter Notebook

**Project Category:** Data science | E-commerce Analytics | Business Intelligence
