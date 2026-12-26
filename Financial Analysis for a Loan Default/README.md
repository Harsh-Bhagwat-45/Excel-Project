
# Loan Risk & Financial Analysis | Excel

An end-to-end financial analytics project analyzing **138,260 loan records** to identify default patterns, portfolio concentration, and borrower-related risk characteristics using Microsoft Excel.

**Tools:** Excel · Power Query · Power Pivot · DAX · Pivot Tables · Interactive Slicers

---

## Dashboard Preview

![Loan Risk Analysis Dashboard](documentation/dashboard.png)

---

## Key Performance Indicators

| Metric | Value |
|---|---:|
| Total Customer Records | 138,260 |
| Non-Default Records | 104,112 |
| Default Records | 34,148 |
| Default Rate | 24.70% |
| Total Loan Amount | ₹45,45,54,60,000 |
| Average Credit Score | 700 |
| Average Interest Rate | 3.08% |

---

## Business Problem

Financial institutions need to understand loan portfolio performance, identify concentrations of defaults, and evaluate borrower-related financial characteristics to support credit risk analysis.

This project addresses the following questions:

- Which loan segments contribute the most defaults?
- How are defaults distributed across credit score and debt-to-income categories?
- Which loan purposes contribute the largest share of loan amounts?
- How do default rates vary across property occupancy types?
- How are default records distributed by existing open credit status?

---

## Key Business Insights

| Analysis | Finding |
|---|---|
| Portfolio Performance | 24.70% of analyzed loan records are classified as defaults. |
| Loan Size | Low-value loans account for approximately 85.9% of total defaults. |
| Debt-to-Income Ratio | The low DTI category contributes 57.4% of default records. |
| Credit Score | The high credit score category recorded 13,049 defaults, the highest default count among the three categories. |
| Loan Purpose | Purpose 3 and Purpose 4 collectively account for approximately 72.8% of the total loan amount. |
| Property Occupancy | Investment properties recorded the highest displayed default rate of 30%. |
| Open Credit | Approximately 99.7% of default records belong to the no-open-credit category. |

Default counts and default rates are interpreted separately to avoid misleading comparisons between segments with different loan volumes.

---

## Dataset Overview

| Attribute | Details |
|---|---:|
| Source Records | 148,670 |
| Analyzed Records | 138,260 |
| Excluded Records | 10,410 |
| Original Columns | 34 |
| Power Query Queries | 5 |
| Power Pivot Tables | 5 |
| DAX Measures | 7 |

**Dataset Source:** [Loan Default Dataset – Kaggle](https://www.kaggle.com/datasets/yasserh/loan-default-dataset)

The source dataset and prepared dataset are maintained separately to preserve the original data and support reproducible analysis.

---

## Analytical Workflow

```mermaid
flowchart TD
    A[Source Dataset] --> B[Prepared Dataset]
    B --> C[Power Query: Cleaning and Transformation]
    C --> D[Feature Engineering]
    D --> E[Power Pivot Data Model]
    E --> F[DAX Measures]
    F --> G[Pivot Tables and Charts]
    G --> H[Interactive Dashboard]
    H --> I[Business Insights]
```

---

## Technical Implementation

### Data Cleaning & Transformation

- Corrected data types and standardized categorical values.
- Removed duplicate records and unnecessary columns.
- Handled missing and zero income values.
- Corrected DTI percentage scaling.
- Standardized loan purpose, property occupancy, construction type, credit worthiness, and open credit categories.

### Feature Engineering

Created conditional columns to segment loan records into meaningful analytical categories.

| Feature | Classification |
|---|---|
| Loan Size | Low, Medium, High |
| Credit Score | Low, Average, High |
| DTI Ratio | Low, Average, High |
| Loan Status | Safe, Risky |

Status classification uses 0 for Non-Default and 1 for Default, based on published analyses of the source dataset.

### Data Modeling

Developed a relational Power Pivot model connecting five tables through ID-based relationships.

- Actual Data
- Customer Info
- Loan Details
- Credit & Risk
- Property Info

![Power Pivot Data Model](documentation/data_flow.png)

### DAX Measures

Developed seven measures to calculate business KPIs:

- Total Customer
- Total Loan Amount
- Safe Customer
- Default / Risky Customer
- Default Rate
- Average Credit Score
- Average Interest Rate

### Data Quality & Validation

- Compared source and prepared records using IDs.
- Verified record uniqueness and column-level data quality.
- Validated classification rules.
- Reconciled non-default and default records.
- Verified KPI consistency across Pivot Tables and dashboard visuals.

---

## Interactive Dashboard

The dashboard contains seven visualizations covering loan performance, credit risk and financial distribution.

Users can explore portfolio segments through five interactive slicers:

- Loan Purpose
- Loan Category
- Open Credit
- Credit Score Category
- Occupancy Type

---

## Repository Structure

```text
Loan Risk & Financial Analysis/
│
├── datasets/
│   ├── source/
│   │   └── Loan_Default.xlsx
│   └── prepared/
│       └── Financial data.xlsx
│
├── documentation/
│   ├── dashboard.png
│   └── data_flow.png
│
├── Financial_Analysis_working_dashboard.xlsx
└── readme.md
```

## Explore the Project

- [Working Excel Dashboard](Financial_Analysis_working_dashboard.xlsx)
- [Source Dataset](datasets/source/Loan_Default.xlsx)
- [Prepared Dataset](datasets/prepared/Financial%20data.xlsx)
- [Dashboard Preview](documentation/dashboard.png)
- [Data Model](documentation/data_flow.png)

The working workbook contains the complete analytical implementation, including Power Query transformations, Power Pivot relationships, DAX measures, Pivot Tables, interactive charts, and business insights.

To refresh the project on another computer, update the dataset path in Power Query Data Source Settings.

---

## Conclusion

This project demonstrates the complete analytical process of transforming raw loan data into structured, interactive, and business-oriented financial insights.

It highlights practical skills in data preparation, feature engineering, data modeling, data validation, and financial portfolio analysis using Microsoft Excel.
