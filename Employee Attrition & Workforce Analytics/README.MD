
# Employee Attrition & Workforce Analytics | Excel

An end-to-end HR analytics project analyzing **1,470 employees** to understand workforce characteristics, employee attrition patterns, and retention opportunities through an interactive dashboard.

**Tools:** Excel · Power Query · Power Pivot · DAX · Pivot Tables · Interactive Slicers

---

## Dashboard Preview

![Employee Attrition and Workforce Analytics Dashboard](documentation/Hr_analytics_dashboard.png)

---

## Key Performance Indicators

| Metric | Value |
|---|---:|
| Total Employees | 1,470 |
| Attrition Count | 237 |
| Attrition Rate | 16.12% |
| Average Monthly Salary | ₹6,503 |
| Overtime Employees | 416 |
| Non-Attrition Employees | 1,233 |

---

## Business Problem

Employee attrition increases recruitment costs, affects workforce productivity, and creates challenges in retaining experienced employees.

This project addresses the following questions:

- Which departments and job roles record the highest attrition counts?
- Which employee age groups contribute most to attrition?
- How does attrition vary across salary groups?
- What is the relationship between overtime and employee attrition?
- Which workforce segments require further retention analysis?

---

## Key Business Insights

| Analysis | Finding |
|---|---|
| Overall Attrition | 237 out of 1,470 employees left the organization, representing a 16.12% attrition rate. |
| Department | Research & Development recorded 133 departures, followed by Sales (92) and Human Resources (12). |
| Age Group | Employees aged 26–35 accounted for approximately 49% of total attrition. |
| Compensation | Employees in the up-to-5k salary slab accounted for 163 departures, approximately 69% of total attrition. |
| Gender | Male employees accounted for 63.29% and female employees for 36.71% of total attrition. |
| Job Role | Laboratory Technicians recorded the highest attrition count (62), followed by Sales Executives (57) and Research Scientists (47). |

### Overtime and Attrition Analysis

| Metric | Overtime: Yes | Overtime: No |
|---|---:|---:|
| Total Employees | 416 | 1,054 |
| Attrition Count | 127 | 110 |
| Attrition Rate | 30.53% | 10.44% |

Employees working overtime recorded an attrition rate approximately **2.92 times as high** as employees without overtime, indicating a strong observed association between overtime and employee attrition.

Attrition counts, group-specific attrition rates, and shares of total attrition are interpreted separately. Observed associations do not establish causation.

---

## Dataset Overview

The original HR dataset was logically organized into eight subject-specific sheets alongside the master employee dataset to support data understanding and relational modeling.

| Dataset | Description |
|---|---|
| HR Analytics | Master employee dataset |
| Employee Details | Employee demographics |
| Job Information | Department, job role, travel, and overtime |
| Education Information | Education and training |
| Experience & Career | Experience, tenure, and career progression |
| Salary & Compensation | Income and compensation |
| Job Satisfaction & Rating | Satisfaction, performance, and work-life balance |
| Other HR Factors | Distance from home and stock options |
| Target Variable | Employee attrition status |

| Project Metric | Value |
|---|---:|
| Original Records | 1,480 |
| Final Unique Employees | 1,470 |
| Original Master Columns | 38 |
| Transformed Master Columns | 36 |
| Power Query Queries | 9 |
| Power Pivot Tables | 9 |
| DAX Measures | 6 |

The original and prepared datasets are maintained separately to preserve source data and support reproducible analysis.

---

## Analytical Workflow

```mermaid
flowchart TD
    A[Raw HR Dataset] --> B[Logical Dataset Organization]
    B --> C[Power Query: Data Ingestion]
    C --> D[Data Profiling and Validation]
    D --> E[Data Cleaning and Transformation]
    E --> F[Power Pivot Data Model]
    F --> G[DAX Measures]
    G --> H[Pivot Tables and Charts]
    H --> I[Interactive Dashboard]
    I --> J[Business Insights]
```

---

## Technical Implementation

### Data Cleaning & Transformation

Nine queries were imported and processed using the Power Query graphical interface.

- Promoted column headers and assigned appropriate data types.
- Removed duplicate employee IDs from the master and Employee Details queries.
- Removed redundant columns, including EmployeeCount, Over18, and StandardHours, from the master query.
- Removed unnecessary empty columns from Job Information.
- Handled missing YearsWithCurrManager values by replacing them with zero.
- Removed blank rows and error-containing records from selected columns.
- Added a sequential index to the master table.
- Reordered columns for analytical consistency.

### Data Modeling

Developed a relational Power Pivot model consisting of:

- 9 analytical tables
- 8 table relationships
- HR Analytics as the central analytical table
- EmpID as the common relationship key

![Power Pivot Data Model](documentation/data_model.png)

### DAX Measures

Developed six measures for workforce analytics:

- Total Employees
- Attrition Count
- Attrition Rate
- Average Salary
- Average Employee Age
- Overtime Employees

### Data Quality & Validation

- Performed column profiling and data quality assessment.
- Checked missing values, errors, and data type consistency.
- Verified employee ID uniqueness in the master dataset.
- Reconciled total employees and attrition counts.
- Verified dashboard KPI calculations against Pivot Table results.
- Tested interactive slicers.

Entire-dataset profiling of the transformed master query showed 100% valid values, with no errors or empty values.

---

## Interactive Dashboard

The dashboard contains four KPI cards, six analytical visualizations, and five interactive slicers.

### Analytical Visualizations

- Attrition by Department
- Attrition by Job Role
- Attrition by Age Group
- Attrition by Salary Slab
- Attrition by Overtime
- Attrition by Gender

### Interactive Filters

Gender · Marital Status · Age Group · Department · Salary Slab

---

## Business Recommendations

- Review overtime requirements and workload distribution.
- Evaluate compensation competitiveness across salary groups.
- Assess career development and promotion opportunities.
- Investigate department-specific attrition rates.
- Review role-specific working conditions and employee satisfaction.
- Monitor workforce retention metrics and evaluate retention initiatives.

---

## Repository Structure

```text
Employee Attrition & Workforce Analytics/
│
├── datasets/
│   ├── raw/
│   │   └── HR_Analytics.csv
│   └── prepared/
│       └── HR Analytics Data.xlsx
│
├── documentation/
│   ├── data_model.png
│   └── Hr_analytics_dashboard.png
│
├── Hr_working_dashboard.xlsx
└── README.MD
```

## Explore the Project

- [Working Excel Dashboard](Hr_working_dashboard.xlsx)
- [Raw Dataset](datasets/raw/HR_Analytics.csv)
- [Prepared Dataset](datasets/prepared/HR%20Analytics%20Data.xlsx)
- [Dashboard Preview](documentation/Hr_analytics_dashboard.png)
- [Data Model](documentation/data_model.png)

The working workbook contains the complete analytical implementation, including Power Query transformations, Power Pivot relationships, DAX measures, Pivot Tables, interactive charts, and business insights.

To refresh the project on another computer, update the prepared dataset path through Power Query Data Source Settings.

---

## Conclusion

This project demonstrates how raw workforce data can be transformed into structured HR insights using Microsoft Excel.

The analysis highlights employee attrition patterns across departments, job roles, compensation groups, and overtime status, supporting evidence-based workforce analysis and retention planning.
