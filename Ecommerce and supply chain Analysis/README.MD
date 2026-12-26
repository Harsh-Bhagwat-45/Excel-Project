
# 📊 Ecommerce Sales & Supply Chain Analysis

An end-to-end data analytics project using Microsoft Excel, Power Query, Power Pivot, and DAX to analyze ecommerce sales, delivery performance, payment patterns, and product performance.

---

## 📌 Project Overview

This project analyzes ecommerce sales and supply chain performance using five interconnected source datasets.

The project covers the complete analytical workflow, from raw data ingestion, data cleaning, transformation, and relational data modeling to KPI development, interactive dashboard creation, and business insight generation.

The objective is to transform raw transactional data into meaningful business insights that support sales and operational decision-making.

---

## 🎯 Business Objectives

- Analyze sales performance and monthly sales trends.
- Identify top-performing products and product categories.
- Understand geographical sales distribution.
- Evaluate delivery efficiency and delays.
- Analyze customer payment preferences.
- Monitor key business performance indicators.
- Identify operational improvement opportunities.

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Data analysis and dashboard development |
| Power Query | Data ingestion, cleaning, and transformation |
| Power Pivot | Relational data modeling |
| DAX | KPI calculations and business measures |
| Pivot Tables | Data aggregation and analysis |
| Charts | Data visualization |
| Slicers | Interactive dashboard filtering |

---

## 📂 Source Datasets

The project uses five raw CSV datasets containing ecommerce transactional and operational information.

| Dataset | Description |
|---|---|
| df_Customers.csv | Customer identifiers and geographical information |
| df_OrderItems.csv | Order items, products, sellers, prices, and shipping charges |
| df_Orders.csv | Order status, purchase timestamps, and delivery information |
| df_Payments.csv | Payment methods, installments, and payment values |
| df_Products.csv | Product categories, weights, and physical dimensions |

The original source datasets are preserved separately from the transformed data.

---

## 🔄 Project Workflow

```text
Raw CSV Datasets
        ↓
Data Ingestion — Power Query
        ↓
Data Profiling & Quality Assessment
        ↓
Data Cleaning & Transformation
        ↓
Excel Worksheets
        ↓
Power Pivot Data Model
        ↓
DAX Measures & KPIs
        ↓
Pivot Tables & Charts
        ↓
Interactive Dashboard
        ↓
Business Insights & Recommendations
```

---

## 🧹 Data Cleaning & Transformation

Power Query was used to prepare the source datasets for analysis.

### Order Items

- Imported raw CSV data.
- Promoted the first row as column headers.
- Assigned appropriate data types.
- Standardized identifier text to uppercase.
- Created a calculated Total Item Value column.

```text
Total Item Value = Price + Shipping Charges
```

### Orders

- Standardized order and customer identifiers.
- Standardized order status values.
- Assigned appropriate date and datetime data types.
- Created delivery duration and delivery status columns.
- Extracted delivery year and month name.
- Preserved missing delivery information where applicable.

Derived columns:

- Duration Days
- Delivereds Status
- Order Delivered Year
- Order Delivered Month Name

### Customers

- Standardized customer identifiers.
- Standardized geographical text values.
- Removed the unnecessary ZIP code column.
- Assigned appropriate data types.

### Products

- Standardized product identifiers.
- Standardized product category names.
- Assigned appropriate numeric data types.
- Removed duplicate records based on product ID.
- Created a Product Volume column.

```text
Product Volume = Length × Height × Width
```

### Payments

- Standardized order identifiers.
- Standardized payment method names.
- Assigned appropriate data types.
- Preserved payment-level information for payment analysis.
- Created an additional aggregated payment table by grouping records by order ID and summing payment values.

---

## 🔍 Data Quality Assessment

Data profiling was performed using Power Query's entire dataset profiling functionality.

The assessment included:

- Column validity
- Missing values
- Data type consistency
- Duplicate product identifiers
- Identifier standardization
- Derived column consistency

Missing delivery timestamps and corresponding derived values were retained rather than replaced with artificial values.

Missing product attributes were also preserved where appropriate.

---

## 🗃️ Data Modeling

A relational data model was developed using Power Pivot to integrate multiple datasets and support analytical calculations.

The model consists of six analytical tables:

- Order Items
- Orders
- Customers
- Products
- Payments
- Aggregated Payments

Relationships were established using customer ID, product ID, and order ID.

### Data Model Diagram

![Power Pivot Data Model](documentation/data_model.png)

---

## 🧮 DAX Measures

A total of 13 DAX measures were developed to calculate business KPIs.

| Measure | Calculation Logic |
|---|---|
| Total Revenue | Sum of product prices |
| Total Shipping | Sum of shipping charges |
| Total Sales | Total Revenue + Total Shipping |
| Total Orders | Distinct count of order IDs |
| Total Customers | Distinct count of customer IDs |
| Average Order Value | Total Sales / Total Orders |
| Average Delivery Days | Average delivery duration |
| Late Order Count | Count of late orders |
| On Time Order Count | Count of on-time orders |
| Null OrderCount | Count of blank delivery statuses |
| Late Order % | Late Order Count / Total Orders |
| On Time % | On Time Order Count / Total Orders |
| Not Delivered % | Null OrderCount / Total Orders |

### Sample DAX Measures

**Total Revenue**

```dax
Total Revenue =
SUM(OrderIteam[price])
```

**Total Shipping**

```dax
Total Shipping =
SUM(OrderIteam[shipping_charges])
```

**Total Sales**

```dax
Total Sales =
[Total Revenue] + [Total Shipping]
```

**Total Orders**

```dax
Total Orders =
DISTINCTCOUNT(Orders[order_id])
```

**Average Order Value**

```dax
Average Order Value =
DIVIDE([Total Sales], [Total Orders])
```

---

## 📊 Exploratory Data Analysis

Pivot Tables were used to aggregate and analyze the transformed data.

The analysis includes:

- Monthly and yearly sales trends
- Sales by product category
- Sales by state
- Delivery performance
- Average delivery duration by state
- Top 10 products by sales
- Payment method distribution
- Overall business KPI analysis

---

## 📈 Key Performance Indicators

| KPI | Value |
|---|---:|
| Total Revenue | ₹3,04,47,873 |
| Total Shipping | ₹39,55,199 |
| Total Sales | ₹3,44,03,072 |
| Total Orders | 89,316 |
| Total Customers | 89,316 |
| Average Order Value | ₹385 |
| Average Delivery Days | 12 Days |
| On-Time Delivery | 92% |
| Late Delivery | 6% |
| Not Delivered / Missing Status | 2% |

---

## 📷 Interactive Dashboard

The dashboard provides a consolidated view of ecommerce sales and supply chain performance.

### Dashboard Features

- Business KPI cards
- Monthly sales trend analysis
- Delivery performance distribution
- Payment method distribution
- Top 10 products by sales
- Top 5 categories by sales
- Geographical sales distribution
- Interactive year and state slicers

### Dashboard Preview

![Ecommerce Sales and Supply Chain Dashboard](documentation/Dashboard.png)

---

## 💡 Key Business Insights

### 1. Sales Performance

- Sales during comparable months of 2018 show strong improvement over 2017.
- April to August recorded strong sales performance.
- December 2017 recorded a notable sales peak.

### 2. Delivery Performance

- Approximately 92% of orders were delivered on time.
- Around 6% were delivered late.
- Approximately 2% had missing delivery status or delivery information.
- Average delivery duration was approximately 12 days.

### 3. Payment Behavior

Credit cards accounted for the largest share of total payment value.

| Payment Method | Share of Payment Value |
|---|---:|
| Credit Card | 72.98% |
| Wallet | 19.35% |
| Voucher | 6.35% |
| Debit Card | 1.32% |

### 4. Product Category Performance

- Toys was the dominant product category.
- The category contributed approximately ₹2.60 crore in total sales.
- Toys accounted for approximately 75.5% of overall sales, indicating significant category concentration.

### 5. Geographical Sales Performance

- São Paulo (SP) was the highest-performing state.
- Rio de Janeiro (RJ) and Minas Gerais (MG) were also major contributors.
- Sales were concentrated in a limited number of geographical regions.

### 6. Product Performance

- The top 10 products generated approximately ₹33.75 lakh in total sales.
- These products accounted for approximately 9.8% of overall sales.

### 7. Average Order Value

- Average order value was approximately ₹385.
- Bundling and cross-selling strategies could be explored to increase basket value.

---

## 🎯 Business Recommendations

| Business Area | Recommendation |
|---|---|
| Sales | Plan inventory using historical demand patterns |
| Logistics | Investigate late deliveries and missing delivery information |
| Product Strategy | Maintain availability of high-performing products |
| Category Strategy | Reduce excessive dependency on a single product category |
| Regional Growth | Investigate opportunities in lower-performing states |
| Payments | Evaluate targeted credit card and wallet promotions |
| Order Value | Test product bundles, cross-selling, and shipping incentives |

---

## 📁 Project Structure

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

---

## ▶️ How to Use This Project

1. Download or clone the repository.
2. Open the project workbook using Microsoft Excel.
3. Explore the transformed data worksheets.
4. Review the Power Query transformation steps.
5. Explore the Power Pivot data model and DAX measures.
6. Review the Pivot Tables and charts.
7. Interact with the dashboard using the available slicers.
8. Review the business insights worksheet.

### Refreshing the Data

The workbook contains Power Query connections to local source files.

To refresh the data on another computer, update the source folder path in Power Query to point to the downloaded source dataset directory, including any dependent source references if required.

Use Excel's Refresh All option after updating the source connections.

---

## 🚀 Skills Demonstrated

- End-to-end data analysis
- Data ingestion
- Data profiling and quality assessment
- Data cleaning and transformation
- Power Query
- Relational data modeling
- Power Pivot
- DAX calculations
- KPI development
- Exploratory data analysis
- Interactive dashboard development
- Business insight generation
- Business recommendations
- Project documentation

---

## 📝 Conclusion

This project demonstrates how raw ecommerce transactional data can be transformed into actionable business insights using Microsoft Excel and its analytical capabilities.

The analysis identifies opportunities to improve delivery performance, diversify product category contributions, optimize regional sales strategies, and increase average order value.

---

## 👨‍💻 Author

**Harshad Bhagwat**

Aspiring Data Engineer | Data Analytics Enthusiast

GitHub: https://github.com/Harsh-Bhagwat-45
