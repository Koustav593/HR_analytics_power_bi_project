#
# 📊 HR ANALYTICS DASHBOARD
### Employee Attrition Analysis Using Microsoft Power BI

<p align="center">
  <b>Transforming HR Data into Actionable Business Insights</b>
  <br/>
  An interactive Business Intelligence project focused on employee attrition,
  workforce demographics, salary trends, and organizational analysis.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-Dashboard-yellow?logo=powerbi" />
  <img src="https://img.shields.io/badge/Data-Analytics-blue" />
  <img src="https://img.shields.io/badge/DAX-Calculations-orange" />
  <img src="https://img.shields.io/badge/Project-HR%20Analytics-green" />
</p>

---
## 📥 Download Power BI Dashboard

The Power BI dashboard file is hosted on Google Drive
because of GitHub's individual file upload limit.

👉 [Download HR Analytics Dashboard (.pbix)](https://drive.google.com/file/d/1HL462qJkdQ0RTeZHs0VuXTpTO9WdQUvd/view?usp=sharing)

After downloading, open the file using Microsoft Power BI Desktop.
---
## 📸 Dashboard Preview

<p align="center">
  <img src="Dashboard.jpg" width="100%" alt="HR Analytics Dashboard"/>
</p>
---
# 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Project Objectives](#-project-objectives)
- [Dashboard Preview](#-dashboard-preview)
- [Project Architecture](#-project-architecture)
- [Project Workflow](#-project-workflow)
- [Dashboard Components](#-dashboard-components)
- [Key Performance Indicators](#-key-performance-indicators)
- [Business Insights](#-business-insights)
- [DAX Calculations](#-dax-calculations)
- [Tools and Technologies](#-tools-and-technologies)
- [Dataset Information](#-dataset-information)
- [Project Structure](#-project-structure)
- [How to Run](#-how-to-run-the-project)
- [Future Improvements](#-future-improvements)
- [Author](#-author)

---

# 🎯 Project Overview

The HR Analytics Dashboard is an interactive Business Intelligence project developed using Microsoft Power BI.

The main purpose of this project is to analyze employee attrition and understand the factors associated with employees leaving an organization.

The dashboard transforms raw Human Resources data into meaningful visual insights, helping users explore employee demographics, departmental performance, salary distribution, job roles, and employee tenure.

Through interactive charts, KPI cards, and slicers, users can explore different aspects of the workforce and identify important attrition patterns.

---

# 🎯 Project Objectives

The major objectives of this project are:

- Analyze overall employee attrition.
- Identify departments with higher attrition rates.
- Understand attrition patterns across different age groups.
- Analyze employee turnover based on salary.
- Explore job-role-wise employee attrition.
- Understand the relationship between employee tenure and attrition.
- Build an interactive dashboard for HR data exploration.
- Present important business insights through data visualization.

---

# 📸 Dashboard Preview

<p align="center">
  <img src="dashboard.png" width="100%" alt="HR Analytics Power BI Dashboard"/>
</p>

*Interactive HR Analytics Dashboard developed using Microsoft Power BI.*

---

## 📂 Dataset Information

The HR Analytics dataset used in this project is publicly available on Kaggle.

- **Dataset Name:** HR Analytics Dataset
- **Source:** Kaggle
- **Domain:** Human Resources Analytics

### 🔗 Dataset Download

[![Kaggle Dataset](https://img.shields.io/badge/Kaggle-Download%20Dataset-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/datasets/anshika2301/hr-analytics-dataset)

**Dataset Link:**  
https://www.kaggle.com/datasets/anshika2301/hr-analytics-dataset

### Dataset Features

The dataset contains employee-related information, including:

- Employee demographics
- Department and job role
- Monthly income
- Education and education field
- Job satisfaction
- Years at company
- Employee attrition status

The dataset is used to analyze workforce distribution, identify employee attrition patterns, and generate meaningful HR insights.

---
# 🏗️ Project Architecture

The following diagram represents the overall architecture of the project.

```mermaid
flowchart TD
    A["📁 HR Analytics Dataset"] --> B["📥 Data Import"]
    B --> C["🔄 Power Query"]
    C --> D["🧹 Data Cleaning & Transformation"]
    D --> E["📊 Data Model"]
    E --> F["🧮 DAX Calculations"]
    F --> G["📈 Power BI Visualizations"]
    G --> H["🎛️ Interactive Dashboard"]
    H --> I["💡 Business Insights"]

    style A fill:#dbeafe,stroke:#2563eb,color:#111827
    style C fill:#fef3c7,stroke:#d97706,color:#111827
    style F fill:#fce7f3,stroke:#db2777,color:#111827
    style H fill:#dcfce7,stroke:#16a34a,color:#111827
    style I fill:#ede9fe,stroke:#7c3aed,color:#111827
```

### Architecture Explanation

| Component | Description |
|---|---|
| Dataset | Contains employee-related HR information |
| Data Import | Imports HR data into Power BI |
| Power Query | Handles data cleaning and transformation |
| Data Model | Organizes data for analysis |
| DAX | Creates calculated columns and measures |
| Visualizations | Displays HR metrics through charts |
| Dashboard | Provides an interactive analytical interface |
| Business Insights | Helps identify employee attrition patterns |

---

# 🔄 Project Workflow

The following flowchart explains the complete development process.

```mermaid
flowchart TD
    A([Start]) --> B["Collect HR Dataset"]
    B --> C["Import Dataset into Power BI"]
    C --> D["Inspect Dataset"]
    D --> E["Clean Missing or Incorrect Data"]
    E --> F["Transform Data Using Power Query"]
    F --> G["Create Calculated Columns"]
    G --> H["Create DAX Measures"]
    H --> I["Build KPI Cards"]
    I --> J["Create Charts and Graphs"]
    J --> K["Add Interactive Slicers"]
    K --> L["Analyze Attrition Patterns"]
    L --> M["Generate Business Insights"]
    M --> N([Dashboard Completed])

    style A fill:#dcfce7,stroke:#16a34a,color:#111827
    style N fill:#dcfce7,stroke:#16a34a,color:#111827
    style E fill:#fef3c7,stroke:#d97706,color:#111827
    style H fill:#dbeafe,stroke:#2563eb,color:#111827
    style M fill:#ede9fe,stroke:#7c3aed,color:#111827
```

### Workflow Description

**Step 1: Data Collection**

Collected the HR Analytics dataset containing employee information.

**Step 2: Data Import**

Imported the dataset into Microsoft Power BI.

**Step 3: Data Cleaning**

Inspected and prepared the dataset using Power Query.

**Step 4: Data Analysis**

Created calculated columns and measures using DAX.

**Step 5: Dashboard Development**

Designed KPI cards, charts, graphs, and interactive slicers.

**Step 6: Insight Generation**

Analyzed employee attrition across multiple HR categories.

---

# 📊 Dashboard Components

The dashboard contains several analytical sections.

## 1. KPI Overview

Displays important workforce metrics:

- Total Employees
- Employees Who Left
- Attrition Rate
- Average Age
- Average Monthly Income
- Average Performance Rating

## 2. Employee Attrition Analysis

Analyzes employee turnover across:

- Age Groups
- Gender
- Department
- Job Role
- Education Field
- Salary Slab
- Years at Company

## 3. Interactive Filtering

The dashboard includes slicers for:

- Department
- Gender
- Age Group
- Marital Status

These slicers allow users to filter the dashboard dynamically.

---

# 📈 Key Performance Indicators

The following KPIs summarize the HR dataset.

| Metric | Value |
|---|---:|
| Total Employees | 1,480 |
| Employees Who Left | 238 |
| Attrition Rate | 16.08% |
| Average Age | 36.9 |
| Average Monthly Income | 6,505 |
| Average Performance Rating | 3.15 |

---

# 🔍 Key Business Insights

## 1. Age-Based Attrition

Employees aged 18–25 have the highest attrition rate of 35.8%.

## 2. Job Role Analysis

Sales Representatives have the highest attrition rate at 39.3%.

Other notable job roles:

- Laboratory Technicians: 23.8%
- Human Resources: 23.1%

## 3. Department Analysis

- Sales department has the highest attrition rate at 20.7%.
- Research & Development has the highest number of employees leaving, with 133 employees.

## 4. Salary-Based Attrition

- Employees earning up to 5K have an attrition rate of 21.6%.
- Employees earning above 15K have an attrition rate of 3.8%.

## 5. Employee Tenure Analysis

Approximately 35% of employees with one year or less of service have left the organization.

---

# 🧮 DAX Calculations

DAX (Data Analysis Expressions) is used to create calculated columns and measures in Power BI.

### 1. Attrition Count

**Calculated Column**

```dax
AttritionCount =
IF(
    'HR_Analytics (1)'[Attrition] = "Yes",
    1,
    0
)
```

**Purpose:** Identifies employees who have left the organization.

### 2. Attrition Rate

**Measure**

```dax
AttritionRate % =
DIVIDE(
    SUM('HR_Analytics (1)'[AttritionCount]),
    SUM('HR_Analytics (1)'[EmployeeCount]),
    0
)
```

**Purpose:** Calculates the percentage of employee attrition.

---

# 🛠️ Tools and Technologies

| Technology | Usage |
|---|---|
| Microsoft Power BI | Dashboard development |
| Power Query | Data cleaning and transformation |
| DAX | Calculated columns and measures |
| GitHub | Project hosting and version control |
| Markdown | Project documentation |

---

# 📂 Dataset Information

**Dataset Name:** HR Analytics Dataset

**Source:** Kaggle

**Domain:** Human Resources Analytics

The dataset contains employee-related information such as:

- Employee demographics
- Department information
- Job roles
- Monthly income
- Education
- Job satisfaction
- Years at company
- Employee attrition status

---

# 📁 Project Structure

```text
HR_analytics_power_BI/
│
├── README.md
│
├── dashboard.png
│
├── HR_dashboard_analytics_anudip_final.pbix
│
└── Dataset/
    └── HR_Analytics.csv
```

---

# 🚀 How to Run the Project

Follow these steps to explore the dashboard:

1. Clone or download this repository.
2. Download the Power BI file:
   `HR_dashboard_analytics_anudip_final.pbix`
3. Install Microsoft Power BI Desktop.
4. Open the `.pbix` file.
5. If prompted, configure the dataset source.
6. Explore the dashboard using interactive slicers.
7. Analyze employee attrition and workforce trends.

---

# 🔮 Future Improvements

Possible future enhancements include:

- Employee attrition prediction using Machine Learning.
- Integration of Python-based predictive models.
- AI-powered HR chatbot for natural-language data queries.
- Automated HR reporting.
- Advanced employee performance analysis.
- More interactive dashboard features.

---

# 💡 Project Conclusion

This project demonstrates how Business Intelligence can transform raw HR data into meaningful business insights.

By using Microsoft Power BI, Power Query, and DAX, the dashboard provides an interactive way to explore employee attrition and workforce trends.

The project highlights the importance of data analytics in supporting informed HR decisions.

---

# 👨‍💻 Author

### Koustav593

**GitHub Profile:**  
https://github.com/Koustav593

---

<p align="center">
  ⭐ If you find this project useful, consider giving this repository a star!
  <br/><br/>
  <b>Thank You for Visiting!</b>
</p>
