# HR Analytics Dashboard – Power BI

An interactive **Human Resources Analytics Dashboard** built with **Microsoft Power BI** to analyze employee attrition, workforce demographics, salary slabs, departments, job roles, satisfaction, and experience.

## Project Overview

This project analyzes **1,480 employee records** and presents HR metrics through an interactive Power BI dashboard.

### Objectives

- Monitor total employees and active employees.
- Measure employee attrition count and attrition rate.
- Analyze attrition by department.
- Compare workforce distribution across salary slabs.
- Analyze attrition by age group and gender.
- Explore job-role attrition and job satisfaction.
- Study attrition across total experience.
- Provide department and age-group slicers for interactive analysis.

## Tools & Technologies

- **Power BI Desktop** – data modeling and dashboard development
- **Power Query** – data loading/transformation
- **DAX** – calculated metrics
- **CSV** – source dataset
- **Git & GitHub** – project version control and portfolio hosting

## Repository Structure

```text
HR_Analytics_Dashboard/
│
├── dashboard/
│   └── HR_Analytics_Dashboard.pbix
│
├── data/
│   └── HR_Analytics.csv
│
├── documentation/
│   ├── DAX_measures.md
│   ├── data_dictionary.csv
│   └── key_insights.md
│
├── screenshots/
│   └── (add Power BI dashboard screenshots here)
│
├── .gitignore
├── LICENSE
└── README.md
```

## Dashboard Contents

The supplied PBIX contains a single dashboard page titled **HR ANALYTICS DASHBOARD** with:

- KPI cards for employee count, attrition count, attrition rate, average age, average years at company, and active employees.
- Department-wise attrition donut chart.
- Salary-slab employee/attrition analysis.
- Job-role and job-satisfaction table.
- Age-group employee distribution.
- Gender-wise attrition analysis.
- Experience-wise attrition analysis.
- Department employee-count funnel.
- Department and age-group slicers.

## Dashboard Preview

![HR Analytics Dashboard](screenshots/dashboard_overview.png)

The dashboard provides an interactive view of employee attrition, workforce demographics, salary slabs, job roles, job satisfaction, experience, and department-wise employee distribution.

## Key Dataset Results

- Total employees: **1,480**
- Attrition count: **241**
- Overall attrition rate: **16.28%**
- Average age: **36.9 years**
- Average years at company: **7.0 years**

See [`documentation/key_insights.md`](documentation/key_insights.md) for additional breakdowns.

## How to Open the Dashboard

1. Install **Power BI Desktop**.
2. Clone or download this repository.
3. Open `dashboard/HR_Analytics_Dashboard.pbix`.
4. If Power BI asks to refresh the data source, select the CSV in `data/HR_Analytics.csv`.
5. Review the model and visuals.
6. Use the Department and Age Group slicers to explore the dashboard.

## GitHub Upload – Quick Steps

### 1. Create a GitHub repository

On GitHub:

1. Sign in.
2. Click **New repository**.
3. Repository name: `HR-Analytics-PowerBI-Dashboard`
4. Add a short description such as:
   `Interactive HR Analytics Dashboard using Power BI to analyze employee attrition and workforce trends.`
5. Choose **Public** if you want to showcase it on your resume/LinkedIn.
6. Do **not** add another README if you are uploading this prepared project folder.
7. Click **Create repository**.

### 2. Open the project folder

Extract this project package and open the folder in File Explorer or VS Code.

### 3. Open Git Bash / Terminal in the folder

Run:

```bash
git init
git add .
git status
git commit -m "Add HR Analytics Power BI dashboard project"
git branch -M main
git remote add origin YOUR_GITHUB_REPOSITORY_URL
git push -u origin main
```

Replace `YOUR_GITHUB_REPOSITORY_URL` with the repository URL GitHub gives you.

### 4. Verify on GitHub

Refresh the repository page. You should see:

- `dashboard/`
- `data/`
- `documentation/`
- `screenshots/`
- `.gitignore`
- `LICENSE`
- `README.md`

## Recommended Screenshots

For a stronger portfolio project, open the PBIX in Power BI Desktop and capture:

1. Full dashboard overview.
2. Dashboard filtered by a department.
3. Dashboard filtered by an age group.

Save the images inside `screenshots/`, for example:

```text
screenshots/
├── dashboard_overview.png
├── department_analysis.png
└── age_group_analysis.png
```

Then add them to the README if desired.

## Portfolio / Resume Description

**HR Analytics Dashboard | Power BI**

- Analyzed **1,480 employee records** to evaluate workforce distribution and employee attrition.
- Built an interactive Power BI dashboard with KPI cards, donut, bar, column, pie, area, funnel, table, and slicer-based visualizations.
- Used Power Query and DAX to prepare data and calculate employee, attrition, and workforce metrics.
- Analyzed attrition across departments, salary slabs, age groups, gender, job roles, job satisfaction, and experience.
- Documented the dataset, DAX measures, project structure, and key HR insights for portfolio presentation.

## Data Privacy

The repository contains the dataset supplied for this project. Before making a repository public, confirm that the data does not contain confidential, proprietary, or personally identifiable information that you are not allowed to publish.

## Author

**Divya Sabbarapu**

Data Analyst | SQL | Excel | Power BI | Tableau | Python
