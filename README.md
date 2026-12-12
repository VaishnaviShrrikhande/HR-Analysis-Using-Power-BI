# HR Analytics Dashboard (Power BI)

An end-to-end HR analytics dashboard built in Power BI Desktop. It turns raw HR data into KPIs, charts and filters that show workforce size, attrition and employee demographics.

## Project Objective
Help HR and management answer questions such as:
- How many employees do we have, and how many have left (attrition)?
- Which departments, job roles, age groups or genders see the most attrition?
- What does the workforce look like by demographics, education and income?

## Tools & Skills
- Power BI Desktop
- Power Query (data cleaning and transformation)
- DAX (measures and calculated columns)
- Data visualization (KPI cards, charts, tables, slicers)

## Dataset
- Raw HR employee data in CSV format.
- Fields typically include Employee ID, Age, Gender, Department, Job Role, Education, Monthly Income, Years at Company, and Attrition (Yes/No).
- Source: the CSV files shared in the tutorial video.

## Workflow
1. **Data import**: load the CSV files into Power BI.
2. **Data cleaning (Power Query)**: fix data types, remove duplicates and nulls, and create helper columns such as age groups and attrition flags.
3. **KPI creation (DAX)**: write measures such as total employees, attrition count, attrition rate, active employees and average age.
4. **Visualization**: build charts and tables, such as attrition by department, gender, age group and job role.
5. **Interactivity**: add slicers and filters, such as department, education and gender.
6. **Publish/export**: export the report as PDF or PBIX, or publish it to the Power BI Service.

## Key DAX Measures (examples)
```DAX
Total Employees = COUNTROWS(HR_Data)
Attrition Count = CALCULATE(COUNTROWS(HR_Data), HR_Data[Attrition] = "Yes")
Attrition Rate = DIVIDE([Attrition Count], [Total Employees])
Active Employees = [Total Employees] - [Attrition Count]
Avg Age = AVERAGE(HR_Data[Age])
```

## Dashboard Features
- KPI cards: Total Employees, Attrition, Attrition Rate, Active Employees, Average Age
- Attrition by department, job role, gender, age group and education field
- Interactive slicers for drill-down analysis
- Detail table of employee records

## Key Insights (update with your findings)
- Departments and roles with the highest attrition
- Age groups most likely to leave
- Link between income, tenure and attrition
- Recommendations for retention

## Repository Structure
