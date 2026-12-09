# Olist E-commerce Analytics

### End-to-End Business Analysis | Sales, Customer Behavior, Product Performance & Logistics

\<p align="center">   \<strong>Turning E-commerce Data into Business Insights\</strong> \</p>

---

## Project Overview

This project presents an end-to-end analysis of an e-commerce marketplace using interconnected datasets from the Olist Brazilian E-commerce platform.

The objective is to understand marketplace performance from multiple business perspectives, uncover patterns in customer purchasing behavior, evaluate product performance, investigate delivery operations, and identify the key factors associated with customer dissatisfaction.

Rather than focusing solely on descriptive statistics, the analysis connects business questions with statistical methods and data-driven insights.

## Business Questions

The project investigates the following business questions:

- What are the key drivers of sales and revenue growth?
- How concentrated is product sales value across the product portfolio?
- Which customer segments contribute most to marketplace activity?
- How strong is customer retention, and how does it evolve across cohorts?
- What factors are associated with longer delivery times?
- How does delivery performance relate to customer satisfaction?
- What are the most common themes in dissatisfied customers' reviews?

## Analytical Scope

### 1. Sales & Revenue Analysis

- Monthly sales and order trends
- Average Order Value (AOV)
- Year-over-year performance
- Revenue growth decomposition
- Seasonal demand patterns

### 2. Product & Category Analysis

- Product and category performance
- ABC classification
- Pareto analysis
- Product size and freight cost relationships
- Statistical hypothesis testing

### 3. Customer Analytics

- Purchase frequency and repeat purchase behavior
- RFM customer segmentation
- Cohort retention analysis
- First-purchase category analysis
- Market Basket Analysis

### 4. Logistics & Delivery Analysis

- Delivery time analysis
- Late delivery performance
- Order fulfillment stages
- Geographic distance analysis
- Regional delivery comparisons

### 5. Customer Experience & Satisfaction

- Review score distribution
- Customer dissatisfaction analysis
- Delivery performance and review relationships
- Product and seller dissatisfaction patterns
- Keyword-based analysis of customer review text

## Data Preparation

The project uses nine interconnected datasets covering orders, customers, products, sellers, payments, reviews, order items, geolocation, and product category translations.

The preparation process includes:

- Data type standardization
- Missing-value investigation and treatment
- Duplicate identification and handling
- Data validation
- Data consistency checks
- Preparation of analytical datasets for business analysis

## Tools & Technologies

| Category               | Tools                                                 |
| ---------------------- | ----------------------------------------------------- |
| Programming            | Python                                                |
| Data Manipulation      | Pandas, NumPy                                         |
| Visualization          | Matplotlib, Seaborn                                   |
| Statistical Analysis   | SciPy                                                 |
| Analytical Methods     | EDA, RFM, Cohort Analysis, ABC, Pareto                |
| Statistical Techniques | Correlation Analysis, Hypothesis Testing, Effect Size |

## Key Findings

The analysis identified several important patterns:

- Approximately 97% of customers placed only one order.
- Approximately 15.8% of products accounted for 70% of product sales value.
- Average delivery time was approximately 12.6 days.
- Late deliveries accounted for approximately 6.8% of delivered orders.
- The dissatisfaction rate among orders delivered at least eight days late was approximately 79.3%.

These findings highlight the importance of customer retention, product portfolio concentration, and delivery performance in understanding marketplace outcomes.

*Note: Reported figures are based on the analytical outputs and should be interpreted within the population and filtering criteria of each analysis.*

## Repository Structure

```text
olist-ecommerce-analytics/
│
├── notebooks/
│   ├── 01_Data_Preparation.ipynb
│   └── 02_Ecommerce_Business_Analysis.ipynb
│
├── reports/
│   ├── data_analysis_report.pdf
│   └── dashboard_report.pdf
│
├── images/
│   ├── project_overview.png
│   ├── sales_performance.png
│   ├── product_analytics.png
│   ├── customer_retention.png
│   ├── logistics.png
│   └── customer_experience.png
│
├── dashboard/
│   └── README.md
│
├── requirements.txt
├── .gitignore
└── README.md
```

## Dataset

The project uses the publicly available Brazilian E-Commerce Public Dataset by Olist.

The original dataset contains multiple relational tables representing different aspects of marketplace operations.

The raw data files are not included in this repository. Please refer to the original dataset source for access.

## Project Limitations

- The analysis is based on historical marketplace data and does not establish causality.
- Customer retention results depend on the observation window and cohort definition.
- Review text classification uses keyword-based rules rather than a trained NLP model.
- Delivery performance may be influenced by several factors, including geographic distance and operational conditions.
- Forecasting results should be interpreted in light of the available historical coverage.

## Author

Independent Data Analytics Portfolio Project.

