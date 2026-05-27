# 📊 HR Analytics Dashboard — Employee Attrition Analysis

> An interactive Power BI dashboard to identify key drivers of employee attrition and support data-driven HR decision-making.

![Dashboard Preview](assets/screenshots/dashboard_preview.png)

---

## 🔍 Overview

Employee attrition is one of the most costly challenges organizations face. This project covers the **end-to-end analytics workflow** — from raw data cleaning to an interactive dashboard — analyzing HR data from **1,417 active employees** across 7 departments to uncover patterns behind why employees leave and what the company can do about it.

---

## 📁 Project Structure

```
hr-analytics-dashboard/
│
├── README.md
├── data/
│   └── HR_Analytics.csv               # Raw dataset (1,480 records, 37 features)
├── dashboard/
│   └── HR_Analytics_Dashboard.pbix
└── assets/
    └── screenshots/
        └── dashboard_preview.png
```

---

## 🔄 Workflow

```
Raw CSV Data  →  Data Cleaning (Power Query)  →  Data Modeling (DAX)  →  Dashboard (Power BI)
```

---

## 🧹 Data Cleaning Process (Power Query)

Before building the dashboard, the raw dataset went through a structured cleaning process in **Power Query**:

| Step | Action | Detail |
|---|---|---|
| 1 | **Remove duplicate rows** | Found 16 duplicate `EmpID` entries — removed to ensure one record per employee |
| 2 | **Handle blank values** | `YearsWithCurrManager` had 61 blank rows — filled using median or flagged as unknown |
| 3 | **Standardize inconsistent categories** | `BusinessTravel` had 4 variants: `Travel_Rarely`, `Travel-Frequently`, `Non-Travel`, and `TravelRarely` — standardized to 3 consistent values |
| 4 | **Remove single-value columns** | Dropped `Over18` (all "Y"), `EmployeeCount` (all 1), `StandardWorkingHours` (all 80) — no analytical value |
| 5 | **Correct data types** | Ensured numeric columns (Age, MonthlyIncome, etc.) are set as whole number / decimal, not text |
| 6 | **Rename columns for clarity** | Cleaned column names for readability (e.g. `DistanceFromHome(KM)`, `SalaryHike %`) |

---

## 📌 Key Metrics

| Metric | Value |
|---|---|
| Total Employees | 1,417K |
| Active Employees | 1,186K |
| Attrition Count | **231** |
| Attrition Rate | **16.3%** |
| Average Age | 36.94 years |
| Average Experience | 7.04 years |

---

## 📊 Dashboard Features

**1. KPI Summary (Top Row)**
- Total Employees, Active Employees, Attrition Count, Attrition Rate %, Average Age, Avg Experience

**2. Attrition by Department**
- Donut chart: Operations leads with 36%, followed by Sales (23%) and HR (19%)

**3. Attrition by Salary Slab**
- Highest attrition in the **6–10 LPA** bracket (399 employees)
- Lowest in **10+ LPA** — suggests salary is a key retention lever

**4. Attrition by Job Role & Job Satisfaction**
- Cross-tab matrix: Sales Executive (56), Laboratory Technician (59), Research Scientist (45) are highest-attrition roles
- Job satisfaction score 1 (lowest) consistently drives the most attrition across all roles

**5. Demographics & Trends**
- Age group distribution, attrition by gender (Male 63.2% vs Female 36.8%)
- Attrition trend by total experience — spike visible at early career stage (0–5 years)
- Department-wise employee count for workforce composition

---

## 🗂️ Dataset Description

The dataset contains **37 features** per employee record:

| Category | Features |
|---|---|
| Demographics | Age, AgeGroup, Gender, MaritalStatus, EducationField |
| Job Info | Department, JobRole, JobLevel, BusinessTravel |
| Compensation | MonthlyIncome, SalarySlab, DailyRate, HourlyRate, SalaryHike% |
| Satisfaction | JobSatisfaction, EnvironmentSatisfaction, RelationshipSatisfaction, WorkLifeBalance |
| Tenure | YearsAtCompany, YearsInCurrentRole, YearsSincePromotion, YearsWithCurrentManager |
| Performance | PerformanceRating, JobInvolvement, TrainingsLastYear |
| **Target** | **Attrition (Yes/No)** |

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| **Power Query** | Data cleaning & transformation |
| **Power BI Desktop** | Dashboard development & visualization |
| **DAX** | Calculated measures and KPIs |
| **CSV / Excel** | Raw data source |

---

## 💡 Business Recommendations

Based on the dashboard findings:

- **Focus retention efforts on Operations & Sales** — highest attrition departments
- **Review compensation in the 0–3 LPA bracket** — second-highest attrition group
- **Address early-career turnover** — employees with 0–5 years experience are most at risk
- **Improve job satisfaction scores** — score of 1 is a strong attrition predictor across all roles
- **Monitor overtime** — overtime workers show significantly higher attrition rates

---

## 🚀 How to Use

1. Clone this repository:
   ```bash
   git clone https://github.com/elsaveroo/hr-analytics-dashboard.git
   ```

2. Open the dashboard:
   - Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)
   - Open `dashboard/HR_Analytics_Dashboard.pbix`

3. To reconnect data source:
   - Go to **Transform Data → Data Source Settings**
   - Update the path to `data/HR_Analytics.csv`
