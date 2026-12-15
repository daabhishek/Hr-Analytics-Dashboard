<div align="center">

# 📊 HR Analytics Dashboard
### Why are employees leaving? An end-to-end employee attrition analysis

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Power%20Query-1E90FF?style=for-the-badge)
![DAX](https://img.shields.io/badge/DAX-0B1F4B?style=for-the-badge)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)

![Dashboard](images/dashboard.png)

</div>

## 📌 At a Glance
| 👥 Employees | 🚪 Left | 📉 Attrition Rate | 🎂 Avg Age | 💰 Avg Monthly Salary | ⏳ Avg Tenure |
|:---:|:---:|:---:|:---:|:---:|:---:|
| **1,470** | **237** | **16.1%** | **37** | **6.5K** | **7 yrs** |

## 1. Business Problem
The company has **1,470 employees**, and **237 of them left**. HR wants to know who is leaving, from which roles and pay bands, and how early, so it can reduce attrition.

## 2. Business Questions
1. How big is the attrition problem overall?
2. Which age groups and salary slabs lose the most employees?
3. Which job roles and departments are most affected?
4. Does job satisfaction affect who leaves?
5. How long do employees stay before leaving?
6. What actions can HR take?

## 3. Dataset
- File: `HR_Analytics.xlsx` (employee-level data, 38 columns)
- Key columns: Age, AgeGroup, Attrition, Department, EducationField, Gender, JobRole, JobSatisfaction, MonthlyIncome, SalarySlab, OverTime, YearsAtCompany
- Raw file: 1,480 rows, covering 1,470 unique employees

## 4. Project Workflow
```mermaid
flowchart LR
    A[CSV file] --> B[Excel workbook]
    B --> C[Power Query<br/>cleaning]
    C --> D[Power BI<br/>dashboard]
    D --> E[Insights and<br/>recommendations]
```

**Step 1: CSV to Excel.** The source `HR_Analytics.csv` was converted to an Excel workbook (`.xlsx`).

![CSV to Excel](images/csv_to_excel.png)

**Step 2: Cleaning in Power Query.** Applied steps: Source, Navigation, Promoted Headers, Changed Type, Removed Duplicates, Inserted Conditional Column (`Attrition_Count`), Changed Type, Removed Duplicates (on `EmpID`).
- Removed duplicate records. The raw 1,480 rows came down to 1,473 after the first step, and to exactly 1,470 after removing duplicates on `EmpID`, so every employee is counted once
- Added `Attrition_Count`, a conditional column that turns the Yes/No attrition flag into a number
- Used the `AgeGroup` (18-25, 26-35, 36-45, 46-55, 55+) and `SalarySlab` (Upto 5k, 5k-10k, 10k-15k, 15k+) bands for segment comparison
- Note: `YearsWithCurrManager` has 57 blanks. They were left as they are, since this column is not used in the dashboard

![Power Query](images/power_query_cleaning.png)

**Step 3: Building in Power BI.** 6 KPI cards, 6 charts, a job satisfaction matrix and department slicers, with DAX measures for Total Employees, Attrition, Attrition Rate, Avg Age, Avg Salary and Avg Years.

![Power BI](images/powerbi_build.png)

## 5. Dashboard Contents
6 KPI cards, 6 charts (attrition by education field, age group, gender, salary slab, job role and years at company), a job satisfaction matrix by role, and department slicers.

## 6. Key Insights

> Counts show where the volume is. Rates show where the risk is. Reading both matters.

### 🎯 Insight 1: Young and low-paid employees leave the most
The 18-25 group has the highest attrition rate (**35.8%**). **163 of 237 leavers (69%)** earned up to 5K per month, and that slab has a 21.8% rate vs 3.8% in the 15k+ slab.

<img src="images/insight_age_salary.png" width="640" alt="Attrition rate by age group and salary slab">

### 🎯 Insight 2: Sales Representatives are the biggest risk
Laboratory Technicians lose the most people (62), but Sales Representatives have the highest rate at **39.8%**, nearly 4 in 10.

<img src="images/insight_job_role.png" width="640" alt="Attrition rate by job role">

### 🎯 Insight 3: Unhappy employees and new joiners leave first
Job satisfaction 1 has **22.8%** attrition vs **11.3%** for score 4. **102 of 237 leavers (43%)** left within 2 years, peaking at year 1 (59 leavers).

<img src="images/insight_satisfaction_tenure.png" width="640" alt="Attrition by job satisfaction and tenure">

### 🎯 Insight 4: Overtime is the loudest warning signal
Employees working overtime leave at **30.5%** vs **10.4%** without overtime. Single employees (25.5%), frequent travellers (24.9%) and those with no stock options (24.4%) also leave more. The overall average is 16.1%.

<img src="images/insight_overtime_segments.png" width="640" alt="Attrition rate by work-condition segment">

## 7. Recommendations
| # | Action | Why |
|:-:|---|---|
| 1 | **Fix the first year** with structured onboarding, a buddy and 90-day check-ins | Year 1 is the biggest exit point |
| 2 | **Review pay in the lowest slab** | It holds 69% of all leavers |
| 3 | **Control overtime** by tracking it and rebalancing workloads | 3x higher attrition with overtime |
| 4 | **Focus on Sales Representatives**: targets, incentives, career path | 39.8% attrition rate |
| 5 | **Run satisfaction pulse surveys** and act early on scores of 1 and 2 | Low satisfaction doubles attrition |

## 8. Repository Structure
```
.
├── HR_Analytics.csv         # Raw dataset
├── HR_Analytics.xlsx        # Dataset converted to Excel
├── HR_Analytics.pbix        # Power BI dashboard
├── HR_Analytics.pdf         # Dashboard export
├── images/                  # dashboard, process and insight visuals
└── README.md
```

## 9. About Me
**Abhishek Dwivedi**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/daabhishek)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/daabhishek)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:abhidwwork@gmail.com)
