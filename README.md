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

Power BI Operations:
These are standard DAX and Power Query steps for an HR attrition dashboard. They aren't copied from the video, because I can't see the formulas on screen. The table is called `HR_Data`, and the column names (`Attrition`, `Age`, `EmployeeCount`) are the usual ones for this dataset. Change them to match your file.

## Power Query (data cleaning)

Add an age group column through **Add Column → Custom Column**:

```
if [Age] < 25 then "18-24"
else if [Age] < 35 then "25-34"
else if [Age] < 45 then "35-44"
else if [Age] < 55 then "45-54"
else "55+"
```

Other cleaning steps:
- Set the correct data types.
- Remove duplicates and nulls.
- Remove columns you don't need.
- Add a flag column: `if [Attrition] = "Yes" then 1 else 0`.

## DAX measures (KPIs)

```DAX
Total Employees = SUM(HR_Data[EmployeeCount])

Attrition Count =
CALCULATE(
    SUM(HR_Data[EmployeeCount]),
    HR_Data[Attrition] = "Yes"
)

Attrition Rate = DIVIDE([Attrition Count], [Total Employees], 0)

Active Employees = [Total Employees] - [Attrition Count]

Avg Age = AVERAGE(HR_Data[Age])

Avg Monthly Income = AVERAGE(HR_Data[MonthlyIncome])

Avg Years at Company = AVERAGE(HR_Data[YearsAtCompany])
```

## Gender-wise measures (for cards or charts)

```DAX
Male Employees =
CALCULATE([Total Employees], HR_Data[Gender] = "Male")

Female Employees =
CALCULATE([Total Employees], HR_Data[Gender] = "Female")

Attrition % by Dept =
DIVIDE([Attrition Count], [Total Employees])
```

You don't need to write the last measure per department. Put `Department` on the chart axis and use `Attrition Count` or `Attrition Rate` as the value.

## Charts

| Chart | Axis | Value |
|---|---|---|
| Attrition by department | Department | Attrition Count |
| Attrition by age group | Age Group | Attrition Count |
| Attrition by gender | Gender | Attrition Count |
| Attrition by job role | JobRole | Attrition Rate |
| Education field | EducationField | Attrition Count |

Add slicers for Department, Gender and Education.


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
