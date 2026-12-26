
# 📊 Employee Attrition & Workforce Analytics

An end-to-end HR analytics project using Microsoft Excel, Power Query, Power Pivot, and DAX to analyze workforce characteristics, employee attrition, and retention opportunities.

---

## 📌 Project Overview

This project transforms raw HR data into a structured analytical model and an interactive dashboard.

The analysis explores employee attrition across departments, job roles, age groups, salary levels, gender, and overtime status to support evidence-based HR decision-making.

## 📷 Dashboard Preview

![Employee Attrition and Workforce Analytics Dashboard](documentation/Hr_analytics_dashboard.png)

---

## 🎯 Business Objectives

- Monitor workforce size and employee attrition.
- Identify departments and job roles with higher attrition counts.
- Analyze attrition across demographic and compensation groups.
- Examine the relationship between overtime and attrition.
- Identify employee retention improvement opportunities.

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Data analysis and reporting |
| Power Query | Data ingestion, cleaning, and transformation |
| Power Pivot | Relational data modeling |
| DAX | KPI calculations and analytical measures |
| Pivot Tables & Charts | Data aggregation and visualization |
| Slicers | Interactive dashboard filtering |

---

## 📂 Dataset Overview

The original HR dataset contains 1,480 records and 38 columns.

The dataset was logically organized into eight subject-specific sheets alongside the master dataset to simplify data understanding and modeling.

| Dataset | Description |
|---|---|
| HR Analytics | Master employee dataset |
| Employee Details | Employee identifiers and demographics |
| Job Information | Department, job role, travel, and overtime |
| Education Information | Education and training |
| Experience & Career | Experience, tenure, and career progression |
| Salary & Compensation | Income, salary slabs, and compensation |
| Job Satisfaction & Rating | Satisfaction, performance, and work-life balance |
| Other HR Factors | Distance from home and stock options |
| Target Variable | Employee attrition status |

### Dataset Summary

| Metric | Value |
|---|---:|
| Raw Records | 1,480 |
| Unique Employees in Final Model | 1,470 |
| Original Master Columns | 38 |
| Transformed Master Columns | 36 |
| Power Query Queries | 9 |

---

## 🔄 Project Workflow

```text
Original HR Dataset
        ↓
Logical Dataset Organization
        ↓
Power Query — Ingestion & Data Profiling
        ↓
Data Cleaning & Transformation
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

Nine queries were imported and processed using the Power Query graphical interface.

| Transformation | Implementation |
|---|---|
| Data Ingestion | Imported nine worksheets from the source workbook |
| Header Promotion | Assigned appropriate column headers |
| Data Type Enforcement | Applied text and whole-number data types |
| Column Pruning | Removed EmployeeCount, Over18, and StandardHours from the master query, along with empty columns from Job Information |
| Missing Value Handling | Replaced missing YearsWithCurrManager values with zero in the master query |
| Deduplication | Removed duplicate employee IDs from the master and Employee Details queries |
| Error Handling | Removed error-containing records from selected columns |
| Row Filtering | Applied filtering and blank-row removal |
| Index Creation | Added a sequential index to the master table |
| Column Reordering | Organized attributes for analysis |

### Data Quality Assessment

Power Query column profiling was used to identify missing values, data errors, and column validity.

Entire-dataset profiling was performed on the master query, which showed 100% valid values, 0% errors, and 0% empty values after transformation.

The final analytical model contains 1,470 unique employees.

---

## 🗃️ Data Modeling

A relational analytical model was developed using Power Pivot.

- 9 analytical tables
- 8 table relationships
- HR Analytics as the central master table
- EmpID as the common relationship key
- 6 DAX measures

### Data Model Diagram

![Power Pivot Data Model](documentation/data_model.png)

---

## 🧮 DAX Measures

| Measure | Calculation Logic |
|---|---|
| Total Employees | Distinct count of employee IDs |
| Attrition Count | Count of employees with Attrition equal to Yes |
| Attrition Rate | Attrition Count / Total Employees |
| Average Salary | Average monthly income |
| Average Employee Age | Average employee age |
| Overtime Employees | Count of employees working overtime |

### Sample DAX Measures

**Total Employees**

```dax
Total Employes =
DISTINCTCOUNT('HR Analytics'[EmpID])
```

**Attrition Count**

```dax
Attrition Count =
CALCULATE(
    COUNT('HR Analytics'[EmpID]),
    'HR Analytics'[Attrition] = "yes"
)
```

**Attrition Rate**

```dax
Attrition Rate =
DIVIDE([Attrition Count], [Total Employes])
```

The sample formulas retain the original measure names used in the analytical workbook.

---

## 📊 Dashboard & Exploratory Data Analysis

Pivot Tables and Pivot Charts were used to analyze six business dimensions:

- Attrition by Department
- Attrition by Job Role
- Attrition by Age Group
- Attrition by Salary Slab
- Attrition by Overtime
- Attrition by Gender

### Dashboard Features

- 4 KPI cards
- 6 analytical charts
- 5 interactive slicers

### Interactive Filters

Gender, Marital Status, Age Group, Department, and Salary Slab.

---

## 📈 Key Performance Indicators

| KPI | Value |
|---|---:|
| Total Employees | 1,470 |
| Attrition Count | 237 |
| Attrition Rate | 16.12% |
| Average Monthly Salary | ₹6,503 |
| Overtime Employees | 416 |
| Non-Attrition Employees | 1,233 |

---

## 💡 Key Business Insights

- **Overall Attrition:** 237 out of 1,470 employees left the organization, representing a 16.12% attrition rate.

- **Department:** Research & Development recorded the highest attrition count (133), followed by Sales (92) and Human Resources (12).

- **Age Group:** Employees aged 26–35 accounted for 116 departures, approximately 49% of total attrition.

- **Salary:** Employees in the up-to-5k salary slab accounted for 163 departures, approximately 69% of total attrition.

- **Gender:** Male employees accounted for 63.29% and female employees for 36.71% of total attrition.

- **Job Role:** Laboratory Technicians recorded the highest attrition count (62), followed by Sales Executives (57) and Research Scientists (47).

### Overtime and Attrition

| Metric | Overtime: Yes | Overtime: No |
|---|---:|---:|
| Total Employees | 416 | 1,054 |
| Attrition Count | 127 | 110 |
| Attrition Rate | 30.53% | 10.44% |

Employees working overtime recorded an attrition rate approximately **2.92 times higher** than employees without overtime, indicating a strong observed association between overtime and employee attrition.

---

## 🎯 Business Recommendations

| Business Area | Recommendation |
|---|---|
| Workload Management | Review overtime requirements and workload distribution |
| Compensation | Evaluate compensation competitiveness across salary groups |
| Career Development | Review promotion and career progression opportunities |
| Departmental Retention | Investigate department-specific attrition rates |
| Job Satisfaction | Assess role-specific working conditions and employee satisfaction |
| Workforce Retention | Monitor attrition metrics and evaluate retention initiatives |

---

## 📁 Project Structure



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


---

## ▶️ How to Use

1. Download or clone the repository.
2. Open `Hr_working_dashboard.xlsx` in Microsoft Excel Desktop with Power Pivot support.
3. Explore the Power Query transformations and Power Pivot data model.
4. Review the DAX measures, Pivot Tables, and charts.
5. Interact with the dashboard using the available slicers.
6. Explore the `BQ & Insights` worksheet.

### Refreshing the Data

Update the Power Query source workbook path to the downloaded `datasets/HR Analytics Data.xlsx` file, including dependent source references if necessary.

Use Excel's **Refresh All** option to refresh the analytical model.

---

## 📋 Analytical Considerations

- Attrition count, group-specific attrition rate, and share of total attrition are distinct metrics.
- Observed relationships between employee characteristics and attrition do not establish causation.
- Missing YearsWithCurrManager values were replaced with zero as part of the original transformation process. This assumes missing tenure represents zero years and may affect tenure-based analysis.

---

## 🚀 Skills Demonstrated

- Data ingestion and logical dataset organization
- Data profiling and quality assessment
- Data cleaning and transformation
- Relational data modeling
- DAX calculations and KPI development
- Exploratory data analysis
- Interactive dashboard development
- HR analytics and business insight generation
- Technical documentation

---

## 👨‍💻 Author

**Harshad Suresh Bhagwat**

GitHub: [Harsh-Bhagwat-45](https://github.com/Harsh-Bhagwat-45)
