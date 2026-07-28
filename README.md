<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=220&section=header&text=HR%20Analytics%20Dashboard&fontSize=50&fontColor=ffffff&fontAlignY=38&desc=Power%20BI%20%7C%20IBM%20Dataset%20%7C%20Employee%20Attrition%20%26%20Performance&descAlignY=58&descSize=17&animation=twinkling" width="100%"/>

<!-- TECH STACK BADGES -->
<p>
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/DAX-5B4FCF?style=for-the-badge&logo=microsoft&logoColor=white"/>
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white"/>
  <img src="https://img.shields.io/badge/SQL-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white"/>
  <img src="https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white"/>
</p>

<!-- METRIC BADGES -->
<p>
  <img src="https://img.shields.io/badge/Employees-1%2C470-4ECDC4?style=flat-square&labelColor=1A1D2E"/>
  <img src="https://img.shields.io/badge/Features-29%20Columns-FFD93D?style=flat-square&labelColor=1A1D2E"/>
  <img src="https://img.shields.io/badge/Dashboard%20Pages-3-5B4FCF?style=flat-square&labelColor=1A1D2E"/>
  <img src="https://img.shields.io/badge/DAX%20Measures-15%2B-FF6B6B?style=flat-square&labelColor=1A1D2E"/>
  <img src="https://img.shields.io/badge/States-8%20Indian%20States-51CF66?style=flat-square&labelColor=1A1D2E"/>
  <img src="https://img.shields.io/badge/Attrition%20Rate-19%25-FF6B6B?style=flat-square&labelColor=1A1D2E"/>
</p>

<!-- PROFILE BADGES -->
<p>
  <a href="https://linkedin.com/in/faizan-shaikh-684509240">
    <img src="https://img.shields.io/badge/LinkedIn-Faizan%20Shaikh-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
  <a href="https://github.com/faizanpredicts">
    <img src="https://img.shields.io/badge/GitHub-faizanpredicts-181717?style=for-the-badge&logo=github&logoColor=white"/>
  </a>
  <a href="mailto:faizanshaikh786511@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-faizanshaikh786511-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/>
  </a>
</p>

<br/>

> **A complete end-to-end HR Analytics project** — from raw IBM employee data to a 3-page professional Power BI dashboard and PDF report.
> Built by **Faizan Shaikh** | Aspiring Data Analyst · Power BI Developer · SQL · Python · Excel · Data Visualization

<br/>

[📊 Screenshots](#-dashboard-screenshots) &nbsp;·&nbsp; [🚀 Quick Start](#-quick-start) &nbsp;·&nbsp; [📁 Project Structure](#️-project-structure) &nbsp;·&nbsp; [📐 DAX Measures](#-dax-measures) &nbsp;·&nbsp; [📈 Key Insights](#-key-insights) &nbsp;·&nbsp; [📖 Docs](#-documentation)

</div>

---

## 📋 Table of Contents

- [✨ Features](#-features)
- [📊 Dashboard Screenshots](#-dashboard-screenshots)
- [🗂️ Project Structure](#️-project-structure)
- [🚀 Quick Start](#-quick-start)
- [📦 Dataset Overview](#-dataset-overview)
- [🧠 Data Model & Architecture](#-data-model--architecture)
- [📐 DAX Measures](#-dax-measures)
- [📈 Key Insights](#-key-insights)
- [🎨 Theme & Design System](#-theme--design-system)
- [📖 Documentation](#-documentation)
- [🔧 Prerequisites & Installation](#-prerequisites--installation)
- [🤝 Contributing](#-contributing)
- [👤 About the Author](#-about-the-author)
- [📄 License](#-license)

---

## ✨ Features

<table>
<tr>
<td width="50%">

### 📊 Dashboard Pages
| # | Page | Key Visuals |
|---|------|-------------|
| 1 | **Executive Overview** | 5 KPI cards, dept headcount, gender split, income |
| 2 | **Attrition Analysis** | Gauge vs target, tenure bands, job role matrix |
| 3 | **Workforce Trends** | Age groups, job levels, gender by dept |

</td>
<td width="50%">

### 🛠️ Technical Highlights
- ⚡ **15+ DAX Measures** — KPIs, ratios, ranks, averages
- 🏗️ **4 Calculated Columns** — AgeGroup, TenureBand, IncomeBand, AttritionFlag
- 🎨 **Custom Gold & Navy Theme** — Applied across all 3 pages
- 📄 **PDF Report** — Pre-built 3-page professional export
- 🔗 **Interactive Slicers** — Filter by Department, Gender, OverTime
- 🔴 **Conditional Formatting** — Color-coded risk indicators in tables

</td>
</tr>
</table>

---

## 📊 Dashboard Screenshots

> 🖱️ **How to take screenshots in Power BI and add to GitHub:**
> 1. Open any dashboard page in **Power BI Desktop**
> 2. Press `Windows + Shift + S` → drag to select the canvas area
> 3. Save the image as `.png` into your `images/` folder
> 4. Reference in README with: `![Title](images/filename.png)`

---

### 🟡 Page 1 — Executive Overview

> **5 KPI cards, dept headcount, gender split, income.**
> Main landing page with 5 KPI cards across the top row, headcount by department (horizontal bar), monthly income by department (vertical bar), gender split donut chart, and total employees by state (pie chart).

![HR Analytics Dashboard](images/Dashboard.png)

<details>
<summary>📌 <b>Visuals breakdown — click to expand</b></summary>

| Visual | Chart Type | Value / Finding |
|--------|-----------|-----------------|
| Total Employees | KPI Card | **1K (1,470)** |
| Attrition Rate % | KPI Card | **0.19 (19%)** |
| Avg Monthly Income | KPI Card | **10.76K** |
| Avg Tenure | KPI Card | **19.81 years** |
| Avg Age | KPI Card | **38.90 years** |
| Headcount by Department | Horizontal Bar | R&D = 790 · Sales = 497 · HR = 183 |
| Monthly Income by Dept | Vertical Bar | R&D highest at ~11K |
| Gender Split | Donut Chart | Male 60.27% · Female 39.73% |
| Total Employees by State | Pie Chart | Delhi 14.01% · Gujarat 13.5% · ... |

</details>

---

### 🔴 Page 2 — Attrition Analysis

> **Gauge vs target, tenure bands, job role matrix.**
> Deep-dive into attrition drivers: gauge vs 15% target, state-wise attrition pie chart, business travel impact bar chart, tenure band horizontal bar, and a full job-role risk matrix table with attrition count and avg income.

![Attrition Analysis](images/Attrition_Analysis.png)

<details>
<summary>📌 <b>Visuals breakdown — click to expand</b></summary>

| Visual | Chart Type | Key Finding |
|--------|-----------|-------------|
| Attrition Rate vs 15% Target | Gauge | **0.19** actual vs **0.15** target 🔴 Above target |
| Attrition Count by State | Pie Chart | Tamil Nadu highest (16.79%) |
| Attrition Rate % by Business Travel | Bar Chart | Travel_Frequently = **~27%** 🔴 |
| Attrition Rate & Count by TenureBand | Horizontal Bar | 0–2 yrs = **~29%** 🔴 Critical |
| Job Role Risk Matrix | Table | Lab Technician: **0.23** highest rate |
| Grand Total (table footer) | Table | 1,470 employees · 274 left · **0.19 rate** |

</details>

---

### 🟣 Page 3 — Workforce Trends

> **Age groups, job levels, gender by dept.**
> Workforce composition view: 4 satisfaction KPI cards, age group combo chart (headcount bars + attrition rate line overlay), job level distribution bar, and a 100% stacked bar showing gender split by department.

![Workforce Trends](images/Workflow_Trends.png)

<details>
<summary>📌 <b>Visuals breakdown — click to expand</b></summary>

| Visual | Chart Type | Key Finding |
|--------|-----------|-------------|
| Avg Job Satisfaction | KPI Card | **2.74 / 4** |
| Avg Environment Satisfaction | KPI Card | **2.70 / 4** |
| Avg Work-Life Balance | KPI Card | **2.87 / 4** |
| Avg Relationship Satisfaction | KPI Card | **2.82 / 4** |
| Age Group — Headcount vs Attrition | Combo Chart | 56+ age has highest attrition spike 📈 |
| Total Employees by Job Level | Horizontal Bar | Junior = **452** (largest group) |
| Employees by Dept & Gender | 100% Stacked Bar | HR has most female % (**41.53%**) |

</details>

---

## 🗂️ Project Structure

```
📦 hr-analytics-dashboard/
│
├── 📄 README.md                              ← You are here
│
├── 📁 data/
│   ├── 📊 HR_Analytics_Dataset.csv           ← Main dataset (1,470 rows × 29 cols)
│   └── 📓 Data_Dictionary.md                 ← Column definitions & business rules
│
├── 📁 dashboard/
│   └── 📄 HR_Analytics_Dashboard.pdf         ← 3-page professional PDF report
│
└── 📁 images/
    ├── 📸 Dashboard.png                      ← Page 1: Executive Overview
    ├── 📸 Attrition_Analysis.png             ← Page 2: Attrition Analysis
    └── 📸 Workflow_Trends.png                ← Page 3: Workforce Trends
```

> 💡 **How to navigate this repo:**
> - **View the PDF report** → open `dashboard/HR_Analytics_Dashboard.pdf`
> - **Explore raw data** → open `data/HR_Analytics_Dataset.csv`
> - **Understand columns** → read `data/Data_Dictionary.md`
> - **Preview visuals** → browse the `images/` folder

---

## 🚀 Quick Start

### Option A — View the PDF Report *(Fastest, no software required)*

```
Open: dashboard/HR_Analytics_Dashboard.pdf
Works in: Adobe Acrobat · Chrome · Edge · any PDF viewer
Contains: 3 pages — Executive Overview, Attrition Analysis, Workforce Trends
```

### Option B — Explore the Raw Dataset

```bash
# 1. Clone the repository
git clone https://github.com/faizanpredicts/hr-analytics-dashboard.git
cd hr-analytics-dashboard

# 2. Open the dataset
#    data/HR_Analytics_Dataset.csv
#    Open with Excel, Google Sheets, or Python (pandas)
```

### Option C — Read the Data Dictionary

```
Open: data/Data_Dictionary.md
Explains every column, its data type, and the business rules behind it
```

### Option D — Rebuild the Dashboard Yourself *(Optional)*

```
Import data/HR_Analytics_Dataset.csv into Power BI Desktop and follow
the Data Model & Architecture and DAX Measures sections below to
recreate the dashboard from scratch.
```

---

## 📦 Dataset Overview

<div align="center">

| Property | Value |
|----------|-------|
| **Source** | IBM HR Analytics (Kaggle) — Enhanced |
| **Rows** | 1,470 employees |
| **Columns** | 29 features |
| **Target Variable** | `Attrition` (Yes / No) |
| **Attrition Rate** | 19% overall — 274 employees left |
| **Departments** | Sales · Research & Development · Human Resources |
| **Regions** | 8 Indian states |
| **Monthly Income Range** | 1,000 – 25,000 (dataset's original numeric scale) |

</div>

> 💬 **Note:** `MonthlyIncome` values are shown exactly as provided in the dataset and are not tied to a specific currency.

### 📋 Feature Categories

```python
DEMOGRAPHIC     = ['Age', 'Gender', 'MaritalStatus', 'EducationField']
ORGANIZATIONAL  = ['Department', 'JobRole', 'JobLevel', 'BusinessTravel']
FINANCIAL       = ['MonthlyIncome', 'PercentSalaryHike', 'StockOptionLevel']
SATISFACTION    = ['JobSatisfaction', 'EnvironmentSatisfaction',
                   'WorkLifeBalance', 'RelationshipSatisfaction']
EXPERIENCE      = ['YearsAtCompany', 'YearsInCurrentRole',
                   'TotalWorkingYears', 'NumCompaniesWorked']
DERIVED         = ['AgeGroup', 'TenureBand', 'IncomeBand', 'AttritionFlag']
TARGET          = ['Attrition']   # Binary: Yes / No
```

---

## 🧠 Data Model & Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                     POWER BI DATA FLOW                           │
│                                                                  │
│   data/HR_Analytics_Dataset.csv                                  │
│              │                                                   │
│              ▼                                                   │
│   ┌──────────────────────┐                                       │
│   │    Power Query (ETL) │  Fix types · Add AttritionFlag        │
│   └──────────┬───────────┘                                       │
│              │                                                   │
│              ▼                                                   │
│   ┌──────────────────────────────────────────────────────────┐   │
│   │         HR_Employees  (Single Fact Table)                │   │
│   │                                                          │   │
│   │  29 original columns  +  4 calculated columns (DAX)     │   │
│   │                                                          │   │
│   │  AgeGroup     = SWITCH(TRUE(), Age<=25, "18-25", ...)   │   │
│   │  TenureBand   = SWITCH(TRUE(), Yrs<=2, "0-2 yrs", ...) │   │
│   │  IncomeBand   = SWITCH(TRUE(), Inc<3000, "<3K", ...)    │   │
│   │  AttritionFlag = IF(Attrition="Yes", 1, 0)              │   │
│   └──────────────────────────────────────────────────────────┘   │
│              │                                                   │
│              ▼                                                   │
│     15+ DAX Measures  →  3 Dashboard Pages  →  PDF Export       │
└──────────────────────────────────────────────────────────────────┘
```

### Power Query — M Code *(applied in Transform Data step)*

```m
let
    Source     = Csv.Document(File.Contents("data/HR_Analytics_Dataset.csv"),
                     [Delimiter=",", Encoding=65001]),
    Headers    = Table.PromoteHeaders(Source),
    TypedTable = Table.TransformColumnTypes(Headers, {
                     {"Age",             Int64.Type},
                     {"MonthlyIncome",   Int64.Type},
                     {"JobSatisfaction", Int64.Type},
                     {"YearsAtCompany",  Int64.Type},
                     {"Attrition",       type text}
                 }),
    AddFlag    = Table.AddColumn(TypedTable, "AttritionFlag",
                     each if [Attrition] = "Yes" then 1 else 0,
                     Int64.Type)
in
    AddFlag
```

---

## 📐 DAX Measures

> This project contains **15+ DAX measures**. Below are some of the key measures used throughout the dashboard.
> Right-click `HR_Employees` table in the Fields pane → **New Measure** → paste a formula → press Enter.

```dax
-- Total headcount
Total Employees = COUNTROWS(HR_Employees)

-- Employees who left the company
Attrition Count =
    CALCULATE(COUNTROWS(HR_Employees), HR_Employees[Attrition] = "Yes")

-- Attrition rate — format as Percentage in Measure Tools tab
Attrition Rate % =
    DIVIDE([Attrition Count], [Total Employees], 0)

-- Average monthly income across the workforce
Avg Monthly Income = AVERAGE(HR_Employees[MonthlyIncome])

-- Rank job roles by attrition rate (used in the risk-matrix table)
Role Attrition Rank =
    RANKX(ALL(HR_Employees[JobRole]), [Attrition Rate %], , DESC, DENSE)

-- Composite satisfaction index (average of all 4 satisfaction scores)
Satisfaction Index =
    DIVIDE(
        AVERAGE(HR_Employees[JobSatisfaction])         +
        AVERAGE(HR_Employees[EnvironmentSatisfaction]) +
        AVERAGE(HR_Employees[WorkLifeBalance])         +
        AVERAGE(HR_Employees[RelationshipSatisfaction]),
        4
    )
```

---

## 📈 Key Insights

### 🚨 Attrition Risk Summary

```
RISK FACTOR                          ATTRITION RATE    STATUS
──────────────────────────────────────────────────────────────────
0–2 Years Tenure (New Joiners)           ~29%          🔴 CRITICAL
Frequent Business Travelers              ~27%          🔴 HIGH
Laboratory Technician Role               23%           🔴 HIGH
Research Director Role                   21%           🔴 HIGH
Sales Executive Role                     20%           🟠 MEDIUM
Non-Travel Employees                     19%           🟡 WATCH
──────────────────────────────────────────────────────────────────
Company Average                          19%           📊 BASELINE
Target                                   15%           🎯 GOAL
```

### 📊 Department Summary

| Department | Headcount | % of Total | Attrition Rate | Avg Income |
|-----------|-----------|-----------|----------------|------------|
| Research & Development | 790 | 53.7% | 18.7% | 11,359 |
| Sales | 497 | 33.8% | 18.1% | 10,352 |
| Human Resources | 183 | 12.5% | 19.7% | 9,285 |

### 🏆 Job Role Risk Matrix *(Page 2 — Attrition Analysis)*

| Job Role | Headcount | Attrition Count | Attrition Rate | Avg Income | Risk |
|----------|-----------|-----------------|----------------|------------|------|
| Laboratory Technician | 121 | 28 | **0.23** | 11,101 | 🔴 HIGH |
| Research Director | 151 | 32 | **0.21** | 11,392 | 🔴 HIGH |
| Sales Executive | 157 | 32 | **0.20** | 10,357 | 🔴 HIGH |
| Healthcare Representative | 132 | 24 | 0.18 | 11,254 | 🟠 MEDIUM |
| Manufacturing Director | 144 | 26 | 0.18 | 11,603 | 🟠 MEDIUM |
| Manager | 377 | 68 | 0.18 | 10,412 | 🟠 MEDIUM |
| Research Scientist | 112 | 20 | 0.18 | 11,331 | 🟠 MEDIUM |
| Sales Representative | 179 | 28 | **0.16** | 10,402 | 🟢 LOW |
| Human Resources | 97 | 16 | **0.16** | 9,442 | 🟢 LOW |
| **Grand Total** | **1,470** | **274** | **0.19** | **10,761** | |

### 👥 Workforce Trends *(Page 3)*

| Satisfaction Dimension | Score | Rating |
|------------------------|-------|--------|
| Job Satisfaction | **2.74 / 4** | 🟡 Moderate |
| Environment Satisfaction | **2.70 / 4** | 🟡 Moderate |
| Work-Life Balance | **2.87 / 4** | 🟢 Good |
| Relationship Satisfaction | **2.82 / 4** | 🟢 Good |

| Job Level | Name | Headcount |
|-----------|------|-----------|
| Level 1 | Entry | 346 |
| Level 2 | Junior | 452 |
| Level 3 | Mid | 366 |
| Level 4 | Senior | 167 |
| Level 5 | Executive | 139 |

---

## 🎨 Theme & Design System

### Color Palette

```css
/* HR Analytics Dashboard — Gold & Navy Theme */
--navy-bg:       #1A1D2E;   /* Page background               */
--card-dark:     #2D3154;   /* KPI card background           */
--gold-primary:  #F2C811;   /* Title text, borders, accents  */
--gold-dark:     #C9A227;   /* Chart bars, highlights        */
--white:         #FFFFFF;   /* Card values, main text        */
--text-muted:    #9097B8;   /* Labels, subtitles             */
--danger-red:    #FF6B6B;   /* High attrition indicator      */
--success-green: #51CF66;   /* Low attrition, good values    */
--warn-orange:   #FFA94D;   /* Medium risk                   */
```

### Visuals Formatting Guide

| Element | Font | Size | Color |
|---------|------|------|-------|
| Page title | Segoe UI Bold | 28pt | `#F2C811` (Gold) |
| Chart titles | Segoe UI Bold | 13pt | `#F2C811` (Gold) |
| KPI card value | Segoe UI Bold | 36pt | `#FFFFFF` |
| KPI card label | Segoe UI | 11pt | `#F2C811` |
| Axis labels | Segoe UI | 10pt | `#9097B8` |
| Table headers | Segoe UI Bold | 10pt | `#FFFFFF` |
| Data labels | Segoe UI | 10pt | `#FFFFFF` |

---

## 📖 Documentation

| File | Description | Format |
|------|-------------|--------|
| [`dashboard/HR_Analytics_Dashboard.pdf`](./dashboard/HR_Analytics_Dashboard.pdf) | 3-page professional PDF report | PDF |
| [`data/HR_Analytics_Dataset.csv`](./data/HR_Analytics_Dataset.csv) | Raw dataset — 1,470 rows · 29 columns | CSV |
| [`data/Data_Dictionary.md`](./data/Data_Dictionary.md) | Every column explained with data types & business rules | MD |
| [`images/Dashboard.png`](./images/Dashboard.png) | Page 1 screenshot — Executive Overview | PNG |
| [`images/Attrition_Analysis.png`](./images/Attrition_Analysis.png) | Page 2 screenshot — Attrition Analysis | PNG |
| [`images/Workflow_Trends.png`](./images/Workflow_Trends.png) | Page 3 screenshot — Workforce Trends | PNG |

---

## 🔧 Prerequisites & Installation

### PDF Viewer *(required to view the report)*

```
✅ Adobe Acrobat, Chrome, Edge, or any standard PDF viewer
✅ No installation needed — dashboard/HR_Analytics_Dashboard.pdf opens directly
```

### Power BI Desktop *(optional — only needed to rebuild the dashboard)*

```
✅ Power BI Desktop — Free download
   → https://microsoft.com/en-us/download/details.aspx?id=58494
✅ Windows 10 / Windows 11
✅ Minimum 4 GB RAM (8 GB recommended)
✅ No account required to view — only to publish online
```

### Python *(optional — for custom data exploration)*

```bash
pip install pandas numpy

# Verify
python -c "import pandas; print('Ready!')"
```

---

## 🤝 Contributing

Contributions and suggestions are welcome!

```bash
# 1. Fork this repository
# 2. Create a feature branch
git checkout -b feature/your-improvement

# 3. Commit with a clear message
git commit -m "feat: add Department slicer to Attrition page"

# 4. Push and open a Pull Request
git push origin feature/your-improvement
```

### 💡 Ideas for Future Improvements

- [ ] 🤖 Add ML-based attrition predictor (Python + scikit-learn)
- [ ] 📱 Mobile-optimized Power BI layout for all 3 pages
- [ ] 🔄 Automated data refresh pipeline
- [ ] 📧 Scheduled weekly PDF email report
- [ ] 🌍 Multi-country dataset support

---

## 👤 About the Author

<div align="center">

<img src="https://github.com/faizanpredicts.png" width="110" style="border-radius:50%"/>

### Faizan Shaikh

**Aspiring Data Analyst | Power BI Developer | SQL | Python | Excel | Data Visualization**

*Passionate about transforming raw data into actionable business insights through clean dashboards, structured analysis, and compelling visual storytelling.*

<p>
  <a href="https://linkedin.com/in/faizan-shaikh-684509240">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
  &nbsp;
  <a href="https://github.com/faizanpredicts">
    <img src="https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white"/>
  </a>
  &nbsp;
  <a href="mailto:faizanshaikh786511@gmail.com">
    <img src="https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/>
  </a>
</p>

</div>

---

## 📊 Repository Stats

<div align="center">

![GitHub repo size](https://img.shields.io/github/repo-size/faizanpredicts/hr-analytics-dashboard?style=flat-square&color=5B4FCF)
![GitHub last commit](https://img.shields.io/github/last-commit/faizanpredicts/hr-analytics-dashboard?style=flat-square&color=4ECDC4)
![GitHub issues](https://img.shields.io/github/issues/faizanpredicts/hr-analytics-dashboard?style=flat-square&color=FF6B6B)
![GitHub stars](https://img.shields.io/github/stars/faizanpredicts/hr-analytics-dashboard?style=flat-square&color=FFD93D)
![GitHub forks](https://img.shields.io/github/forks/faizanpredicts/hr-analytics-dashboard?style=flat-square&color=51CF66)

</div>

---

## 📄 License

```
MIT License  ©  2026  Faizan Shaikh

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND.
```

---

<div align="center">

**⭐ If this project helped you, please give it a star — it means a lot! ⭐**

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=100&section=footer" width="100%"/>

*Built with ❤️ by [Faizan Shaikh](https://linkedin.com/in/faizan-shaikh-684509240) · [GitHub](https://github.com/faizanpredicts) · [Gmail](mailto:faizanshaikh786511@gmail.com)*

</div>
