# Data Dictionary — HR Analytics Dataset

## Dataset Info
- **Rows:** 1,470 employees
- **Columns:** 29
- **Source:** IBM HR Analytics (Kaggle) — enhanced version
- **File:** `HR_Analytics_Dataset.csv`

---

## Column Definitions

| Column | Type | Values | Description |
|--------|------|--------|-------------|
| EmployeeID | Text | EMP01001–EMP02470 | Unique employee identifier |
| Age | Integer | 18–60 | Employee age in years |
| Gender | Text | Male, Female | Employee gender |
| MaritalStatus | Text | Single, Married, Divorced | Marital status |
| Department | Text | Sales, Research & Development, Human Resources | Work department |
| JobRole | Text | 9 unique roles | Specific job title |
| JobLevel | Integer | 1–5 | Seniority level (1=entry, 5=executive) |
| Education | Integer | 1–5 | Education level (1=below college, 5=doctor) |
| EducationField | Text | 6 fields | Field of study |
| BusinessTravel | Text | Non-Travel, Travel_Rarely, Travel_Frequently | Travel frequency |
| DistanceFromHome | Integer | 1–29 | Commute distance (km) |
| MonthlyIncome | Integer | 1000–25000 | Monthly salary (₹) |
| PercentSalaryHike | Integer | 11–25 | Last year's salary increase % |
| StockOptionLevel | Integer | 0–3 | Stock option tier |
| PerformanceRating | Integer | 3–4 | 3=Excellent, 4=Outstanding |
| JobSatisfaction | Integer | 1–4 | 1=Low, 2=Medium, 3=High, 4=Very High |
| EnvironmentSatisfaction | Integer | 1–4 | Workplace environment rating |
| WorkLifeBalance | Integer | 1–4 | 1=Bad, 2=Good, 3=Better, 4=Best |
| RelationshipSatisfaction | Integer | 1–4 | Manager/peer relationship rating |
| OverTime | Text | Yes, No | Whether employee works overtime |
| YearsAtCompany | Integer | 0–40 | Total years at current company |
| YearsInCurrentRole | Integer | 0–18 | Years in current job role |
| YearsWithCurrManager | Integer | 0–17 | Years under current manager |
| TotalWorkingYears | Integer | 0–40 | Total career experience |
| NumCompaniesWorked | Integer | 0–9 | Number of previous employers |
| TrainingTimesLastYear | Integer | 0–6 | Training sessions in last year |
| HireDate | Date | YYYY-MM-DD | Date of joining |
| State | Text | 8 Indian states | Work location state |
| Attrition | Text | Yes, No | **Target:** Whether employee left |

---

## Key Business Rules

- **Attrition = "Yes"** means the employee has left the company
- **JobSatisfaction ≤ 2** is considered "at-risk"
- **JobLevel 1–2** = Individual contributors
- **JobLevel 3** = Senior/specialist
- **JobLevel 4–5** = Management/executive
- **PerformanceRating 4** = High performer (top 15%)

---

## Correlation Highlights (from analysis)

| Factor | Attrition Impact |
|--------|-----------------|
| Low Job Satisfaction (1-2) | +15% higher attrition |
| Travel Frequently | +25.7% attrition rate |
| Tenure < 2 years | +26.9% attrition rate |
| Income < ₹3,000/month | Significantly higher risk |
| Tamil Nadu location | 26.6% attrition (highest) |
| Maharashtra location | 15.5% attrition (lowest) |
