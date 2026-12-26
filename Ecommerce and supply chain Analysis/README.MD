
# Ecommerce Sales & Supply Chain Analysis | Excel

An end-to-end ecommerce analytics project analyzing **89,316 orders** to evaluate sales performance, delivery efficiency, payment patterns, and product performance through an interactive dashboard.

**Tools:** Excel · Power Query · Power Pivot · DAX · Pivot Tables · Interactive Slicers

---

## Dashboard Preview

![Ecommerce Sales and Supply Chain Dashboard](documentation/Dashboard.png)

---

## Key Performance Indicators

| Metric | Value |
|---|---:|
| Total Revenue | ₹3,04,47,873 |
| Total Shipping Cost | ₹39,55,199 |
| Total Sales | ₹3,44,03,072 |
| Total Orders | 89,316 |
| Total Customers | 89,316 |
| Average Order Value | ₹385 |
| Average Delivery Days | 12 Days |
| On-Time Delivery | 92% |
| Late Delivery | 6% |
| Missing Delivery Status | 2% |

---

## Business Problem

Ecommerce businesses need to monitor sales performance, understand customer purchasing behavior, and optimize supply chain operations to improve business efficiency.

This project addresses the following questions:

- Which products and categories generate the highest sales?
- How does sales performance change over time?
- Which geographical regions contribute the most sales?
- How efficiently are orders delivered?
- Which payment methods contribute the largest payment value?
- What opportunities exist to improve sales and operational performance?

---

## Key Business Insights

| Analysis | Finding |
|---|---|
| Sales Performance | Comparable months of 2018 show strong sales improvement over 2017. |
| Delivery Efficiency | Approximately 92% of orders were delivered on time, with an average delivery duration of 12 days. |
| Delivery Improvement | Around 6% of orders were delivered late, while 2% had missing delivery information. |
| Payment Behavior | Credit cards contributed 72.98% of total payment value, followed by wallets at 19.35%. |
| Category Concentration | Toys generated approximately ₹2.60 crore in sales, accounting for 75.5% of overall sales. |
| Geographical Performance | São Paulo was the highest-performing state, followed by other major contributors including Rio de Janeiro and Minas Gerais. |
| Product Performance | The top 10 products generated approximately ₹33.75 lakh, representing 9.8% of total sales. |
| Average Order Value | An average order value of ₹385 highlights opportunities to explore bundling and cross-selling strategies. |

---

## Dataset Overview

The project integrates five source CSV datasets containing ecommerce transactional and operational information.

| Dataset | Description |
|---|---|
| df_Customers.csv | Customer identifiers and geographical information |
| df_OrderItems.csv | Products, prices, sellers, and shipping charges |
| df_Orders.csv | Order status, purchase timestamps, and delivery information |
| df_Payments.csv | Payment methods, installments, and payment values |
| df_Products.csv | Product categories, weights, and physical dimensions |

| Project Metric | Value |
|---|---:|
| Source Datasets | 5 |
| Total Orders Analyzed | 89,316 |
| Data Model Tables | 6 |
| DAX Measures | 13 |

The original source datasets are preserved separately from the transformed analytical data.

---

## Analytical Workflow

```mermaid
flowchart TD
    A[Raw CSV Datasets] --> B[Power Query: Data Ingestion]
    B --> C[Data Profiling and Validation]
    C --> D[Data Cleaning and Transformation]
    D --> E[Excel Worksheets]
    E --> F[Power Pivot Data Model]
    F --> G[DAX Measures]
    G --> H[Pivot Tables and Charts]
    H --> I[Interactive Dashboard]
    I --> J[Business Insights]
```

---

## Technical Implementation

### Data Cleaning & Transformation

Power Query was used to prepare the source datasets for analysis.

| Dataset | Key Transformations |
|---|---|
| Order Items | Data type correction, identifier standardization, and total item value calculation |
| Orders | Timestamp formatting, delivery duration calculation, delivery status classification, and date extraction |
| Customers | Identifier standardization, geographical text cleaning, and ZIP code removal |
| Products | Category standardization, duplicate product ID removal, and product volume calculation |
| Payments | Payment method standardization and order-level payment aggregation |

Missing delivery information and product attributes were preserved where appropriate.

### Feature Engineering

Derived analytical columns were created to support sales and delivery analysis:

- Total Item Value = Price + Shipping Charges
- Product Volume = Length × Height × Width
- Delivery Duration
- Delivery Status
- Delivery Year
- Delivery Month Name

An additional aggregated payment table was created by grouping payment records based on order ID.

### Data Modeling

Developed a relational Power Pivot model integrating six analytical tables:

- Order Items
- Orders
- Customers
- Products
- Payments
- Aggregated Payments

Relationships were established using order ID, customer ID, and product ID.

![Power Pivot Data Model](documentation/data_model.png)

### DAX Measures

Developed 13 DAX measures covering:

- Revenue, shipping cost, and total sales
- Total orders and customers
- Average order value
- Average delivery duration
- Delivery status counts and percentages

### Data Quality & Validation

- Performed column profiling across entire datasets.
- Checked data types, missing values, and column validity.
- Standardized identifier values.
- Removed duplicate product identifiers.
- Validated derived columns and analytical calculations.
- Compared source and transformed records.
- Verified dashboard KPIs and interactive slicers.

---

## Interactive Dashboard

The dashboard provides a consolidated view of sales and supply chain performance through:

- Business KPI cards
- Monthly sales trends
- Delivery performance distribution
- Payment method distribution
- Top 10 products by sales
- Top 5 categories by sales
- Geographical sales distribution

Interactive year and state slicers enable users to explore performance across different periods and regions.

---

## Business Recommendations

- Plan inventory using historical sales patterns.
- Investigate late deliveries and missing delivery information.
- Reduce excessive dependency on a single product category.
- Maintain availability of high-performing products.
- Explore regional sales growth opportunities.
- Test product bundling and cross-selling strategies to improve average order value.

---

## Repository Structure

```text
Ecommerce and Supply Chain Analysis/
│
├── datasets/
│   └── source dataset/
│       ├── df_Customers.csv
│       ├── df_OrderItems.csv
│       ├── df_Orders.csv
│       ├── df_Payments.csv
│       └── df_Products.csv
│
├── documentation/
│   ├── Dashboard.png
│   └── data_model.png
│
├── Ecommerce & Supply chain Project .xlsx
└── README.MD
```

## Explore the Project

- [Working Excel Dashboard](Ecommerce%20%26%20Supply%20chain%20Project%20.xlsx)
- [Source Datasets](datasets/source%20dataset/)
- [Dashboard Preview](documentation/Dashboard.png)
- [Data Model](documentation/data_model.png)

The working workbook contains the complete analytical implementation, including Power Query transformations, Power Pivot relationships, DAX measures, Pivot Tables, interactive charts, and business insights.

To refresh the project on another computer, update the local dataset paths through Power Query Data Source Settings.

---

## Conclusion

This project demonstrates how ecommerce transactional data can be transformed into actionable sales and operational insights.

It highlights practical skills in data preparation, multi-table integration, relational data modeling, KPI development, interactive dashboard design, and business insight generation using Microsoft Excel.
