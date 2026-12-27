
# Superstore Sales & Profit Analysis | Excel

An end-to-end retail analytics project analyzing **51,290 transaction line items across 25,035 unique orders** to evaluate sales growth, product profitability, regional performance, and customer purchasing patterns through an interactive Excel dashboard.

**Tools:** Microsoft Excel · Excel Formulas · Pivot Tables · Pivot Charts · Conditional Formatting · Slicers · Timeline

---

## Dashboard Preview

![Superstore Sales and Profit Performance Dashboard](documentation/dashboard.png)

---

## Key Performance Indicators

| Metric | Value |
|---|---:|
| Total Unique Orders | 25,035 |
| Distinct Customer Names | 795 |
| Total Sales | ₹1,26,42,905 |
| Total Profit | ₹14,69,035 |
| Profit Margin | 11.62% |

---

## Business Problem

Retail businesses need to monitor sales growth, evaluate profitability, understand customer purchasing patterns, and identify underperforming business segments.

This project addresses the following questions:

- How have sales and profit changed over time?
- Which regions and product categories contribute the most sales?
- Which product categories contain significant non-profitable transactions?
- Which products and customers generate the highest sales?
- Do higher sales always result in higher profitability?

---

## Key Business Insights

| Analysis | Finding |
|---|---|
| Overall Performance | The business generated ₹1.26 crore in sales and approximately ₹14.69 lakh in profit, achieving an 11.62% profit margin. |
| Sales Growth | Annual sales increased by approximately 90.3% between 2011 and 2014. |
| Yearly Performance | 2014 recorded the highest sales of ₹43 lakh, approximately 26.3% higher than 2013. |
| Product Category | Technology generated the highest category sales of approximately ₹47.45 lakh. |
| Category Profitability | Furniture recorded approximately ₹11.23 lakh in sales associated with non-profitable transactions. |
| Regional Performance | The Central region generated the highest regional sales of approximately ₹28.22 lakh. |
| Product Performance | Apple Smart Phone, Full Size recorded the highest product sales of ₹86,936. |
| Customer Profitability | Sean Miller generated ₹35,170 in sales but recorded a loss of ₹410, demonstrating that higher sales do not necessarily imply higher profitability. |

---

## Dataset Overview

| Attribute | Value |
|---|---:|
| Transaction Line Items | 51,290 |
| Unique Orders | 25,035 |
| Distinct Customer Names | 795 |
| Distinct Product IDs | 10,292 |
| Countries | 147 |
| Markets | 7 |
| Regions | 13 |
| Product Categories | 3 |
| Analysis Period | 2011–2014 |

The dataset contains order details, customer information, product attributes, geographical information, sales, profit, quantity, discounts, shipping costs, and order priority.

The prepared CSV was exported from the analytical workbook and is included for reproducibility.

---

## Analytical Workflow

```mermaid
flowchart TD
    A[Superstore Dataset] --> B[Data Understanding and Organization]
    B --> C[Data Preparation]
    C --> D[Excel Formulas and Helper Columns]
    D --> E[Sanity Checks and Conditional Analysis]
    E --> F[Pivot Tables and Charts]
    F --> G[Interactive Dashboard]
    G --> H[Business Insights]
```

---

## Technical Implementation

### Data Preparation

- Organized order, customer, product, and sales information into separate worksheets.
- Reviewed data structure and transaction-level granularity.
- Identified repeated order IDs and calculated distinct order counts.
- Prepared date, category, and financial attributes for analysis.

### Feature Engineering

Created helper columns using Excel formulas.

| Derived Column | Calculation |
|---|---|
| Order Year | YEAR function |
| Order Month | TEXT function |
| Profit Status | IF-based profit classification |
| Shipping Days | Ship Date minus Order Date |

### KPI Calculations & Conditional Analysis

Used Excel formulas and conditional aggregation to analyze:

- Total sales and profit
- Profit margin
- Distinct order counts
- Distinct customer names
- Profitable and non-profitable transactions
- High-priority orders
- Discounted and non-discounted sales

### Data Quality & Validation

- Validated transaction row counts and distinct order counts.
- Compared prepared CSV sales and profit totals with Pivot Table results.
- Reconciled dashboard KPI values.
- Reviewed profit status classifications.
- Verified financial totals across yearly, regional, and product category analyses.

The analysis distinguishes between transaction line items and unique orders. Distinct customer names are reported because a reliable unique customer identifier is not available in the prepared dataset.

---

## Interactive Dashboard

The dashboard provides a consolidated view of retail sales and profitability through:

- Five business KPI cards
- Monthly sales trends by category
- Regional sales and profit comparison
- Sales by category and profitability status
- Top 5 products by sales
- Top 10 customers by sales
- Conditional formatting for ranking tables

### Interactive Filters

- Order Date Timeline
- Product Category
- Customer Segment
- Region

---

## Business Recommendations

- Use historical sales trends to support inventory and demand planning.
- Maintain the availability of high-performing products.
- Investigate non-profitable transactions within the Furniture category.
- Evaluate regional profit margins alongside sales contribution.
- Review customer profitability instead of relying solely on sales rankings.
- Assess discount and shipping cost patterns to identify profitability improvement opportunities.

---

## Repository Structure

```text
Superstore Sales & Profit Analysis/
│
├── datasets/
│   └── prepared/
│       └── Super_store_order.csv
│
├── documentation/
│   └── dashboard.png
│
├── superstore_order_analysis.xlsx
└── README.md
```

## Explore the Project

- [Working Excel Dashboard](superstore_order_analysis.xlsx)
- [Prepared Dataset](datasets/prepared/Super_store_order.csv)
- [Dashboard Preview](documentation/dashboard.png)

The working workbook contains the analytical worksheets, business questions, Excel formulas, sanity checks, conditional analysis, Pivot Tables, charts, and interactive dashboard.

---

## Conclusion

This project demonstrates how retail transaction data can be transformed into actionable sales and profitability insights using Microsoft Excel.

The analysis highlights the importance of distinguishing sales performance from profitability and demonstrates practical skills in formula-based analysis, data validation, conditional analysis, interactive reporting, and business insight generation.
