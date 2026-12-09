# HR Analytics – Employee Attrition Analysis

## Project Overview

This project analyses employee attrition using MySQL. It explores employee data, identifies patterns in workforce turnover, and highlights which employee groups have higher attrition rates.

The analysis uses SQL queries to extract insights and provide data-driven recommendations that can help HR teams improve employee retention.

## Business Problem

Employee attrition creates challenges for organisations, including higher recruitment costs, loss of experienced employees, and workforce planning difficulties.

The goal of this project is to identify the departments, job roles, and employee characteristics associated with higher attrition rates.

## Dataset Information

- **Dataset:** IBM HR Analytics Employee Attrition & Performance (a fictional dataset created by IBM data scientists, used here to demonstrate analytical method)
- **Total records:** 1,470 employees
- **Database:** MySQL
- **Tables:** `employees_raw` (imported data), `employees` (cleaned table)
- **Tool:** MySQL Workbench

## Tools and Technologies

- MySQL
- MySQL Workbench
- SQL (aggregation, `CASE WHEN` bucketing, subqueries, correlated subqueries)

## Data Cleaning and Preparation

- Imported the CSV into MySQL as `employees_raw` using the Table Data Import Wizard.
- Fixed a column name corrupted by an encoding issue during import (`ï»¿Age` renamed to `Age`).
- Checked for missing and NULL values across all columns.
- Checked for duplicate employee numbers and duplicate rows.
- Checked for invalid values (age and income ranges, rating scales) and inconsistent category labels.
- Excluded columns with a single constant value (`EmployeeCount`, `Over18`, `StandardHours`) from the cleaned table.
- Created the `employees` table from the raw data and set `EmployeeNumber` as the primary key.
- Verified the final record count of 1,470 employees.

## SQL Analysis

37 SQL queries were written to investigate employee attrition:

- Overall and department-wise attrition rates
- Job role and demographic breakdowns
- Salary analysis and comparisons
- Overtime and business travel
- Job satisfaction, work-life balance and environment satisfaction
- Experience, tenure and promotion history
- Distance from home, job level and job involvement
- Combined-factor analysis (for example overtime × job level)
- Subqueries and correlated subqueries

## Key Findings

| Business Metric | Result |
|---|---:|
| Total employees | 1,470 |
| Employees who left | 237 |
| Overall attrition rate | 16.12% |
| Overtime employees | 30.53% |
| Non-overtime employees | 10.44% |
| Sales department | 20.63% |
| Sales Representatives | 39.76% |
| Employees under 25 | 39.18% |
| 0–2 years' total experience | 43.90% |
| Job Level 1 working overtime | 52.56% |
| HR department | 19.05% |

## Business Insights and Recommendations

1. **Entry-level employees:** Attrition is higher among early-career staff. Improve onboarding, mentoring and career development.
2. **Sales:** Sales has higher attrition than other departments, with Sales Representatives the highest-risk role. Review targets, incentives and workload.
3. **Overtime:** Employees working overtime leave at roughly three times the rate of those who don't. Review workload distribution and overtime practices.
4. **Employee satisfaction:** Groups reporting low satisfaction, especially low work-life balance, show higher attrition. Improve engagement and workplace support.
5. **Career development:** Review promotion opportunities and provide training to support growth.

Full details are in `04_business_problems_and_recommendations.md`.

## Project Structure

```
HR-Analytics-Employee-Attrition/
├── 01_data_cleaning.sql
├── 02_data_validation.sql
├── 03_business_analysis.sql
├── 04_business_problems_and_recommendations.md
└── README.md
```

## Limitations

- The findings show associations, not causes. Further work with employee feedback and exit interviews would be needed to understand why people leave.
- Some combined-factor groups are small, so their percentages should be read with caution.
- The dataset is fictional, so results illustrate the method and are not conclusions about a real company.

## Conclusion

This project demonstrates MySQL for data cleaning, validation and business analysis. It identifies employee groups and workplace factors associated with higher attrition, which can help HR teams focus their retention efforts.
