# HR Analytics Dashboard

An interactive dashboard for exploring employee attrition: how many people have left, and how leavers are distributed by age, gender, education, salary, tenure, job role and job satisfaction.

## Objective

To help HR teams and managers see where attrition is concentrated, so they can decide where to investigate and focus retention efforts.

## Headline metrics

| Metric | Value |
|---|---|
| Employee count | 1,473 |
| Attrition (employees who left) | 237 |
| Attrition rate | 16.1% |
| Average age | 36.92 years |
| Average salary | 6.50K |
| Average years at company | 7.00 |

These values reflect the view shown in the exported PDF, with no department selected.

## Dashboard components

| Visual | Type | What it shows |
|---|---|---|
| Department selector | Slicer | Filters by Human Resources, Research & Development or Sales |
| KPI row | Cards | The headline metrics above |
| Attrition by gender (titled "Attrition by Age") | Treemap | Male and female leavers |
| Attrition by Education | Donut chart | Share of leavers by education field |
| Attrition by Age | Column chart | Leavers by age group |
| Attrition by Job Satisfaction Level | Matrix | Leavers by job role and satisfaction level (1 to 4) |
| Attrition by SalarySlab | Bar chart | Leavers by salary band |
| Attrition by YearsAtCompany | Area chart | Leavers by length of service |
| Attrition by JobRole | Bar chart | Leavers by job role |

## Key insights

| Factor | Insight | Evidence |
|---|---|---|
| 💰 Salary | Most leavers earn below the 6.50K average | 163 of 237 (69%) earn up to 5K |
| 📅 Tenure | Exits peak at 1 year, with smaller spikes at 5 and 10 years | 1 year: 59, 5 years: 21, 10 years: 18 |
| 👥 Age | The 26-35 group has the most leavers | 116 of 237 (49%) |
| 🎓 Education | Life Sciences, Medical and Marketing dominate | 38%, 27% and 15% (about 80% combined) |
| 💼 Job role | Laboratory Technicians and Sales Executives leave most | 62 and 57 leavers |
| 🚻 Gender | More men leave than women | 140 male, 79 female |

*These are counts of leavers, not attrition rates, so they do not show which group is most likely to leave.*

## Suggested areas to investigate

- Onboarding and support during the first year.
- Pay competitiveness in the lowest salary band.
- Career development for employees aged 26-35.
- Role-specific issues for Laboratory Technicians and Sales Executives.

## How to use

1. Open the dashboard file in Power BI Desktop.
2. Select a department at the top to filter the report.
3. Click a bar or segment to cross-filter related visuals.
4. Scroll within the job satisfaction matrix to see all job roles.

## Interpretation notes

- Most visuals show **counts of leavers, not attrition rates**. A large group may have more leavers simply because it has more employees. Compare rates before drawing conclusions.
- The dashboard shows patterns, not causes.

## Known issues

- The gender treemap is titled "Attrition by Age". It should be "Attrition by Gender".
- The treemap values (140 male, 79 female) total 219, while the attrition card shows 237. The 18-leaver gap should be checked.

## Repository structure

```
├── README.md
├── dashboard.png
├── HR_Analysis_Dashboard.pdf
├── HR_Analysis_Dashboard.pbix  
└── data/
    └── hr_data.csv              
```

## Contact

**Shreya Girase**
- LinkedIn: [Shreya Girase](https://www.linkedin.com/in/shreya-girase-4951aa290/)
- Email: shreyagirase05@gmail.com
