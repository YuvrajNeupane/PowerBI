# HR attrition analysis in Power BI

An interactive Power BI report that shows who is leaving a company, broken down by department, age, salary, job role and job satisfaction. The aim is to help an HR team see where to look first.

![Dashboard filtered to the Sales department, showing 446 employees, 92 leavers and a 20.6% attrition rate](images/hr-dashboard-sales.png)

*The report filtered to the Sales department.*

## Key findings

The dataset covers 1,470 employees, of whom 237 left: an overall attrition rate of 16.1%.

| Question | Finding |
|---|---|
| Which department loses the most people? | Sales has the highest rate (20.6%), then Human Resources (19.0%) and Research & Development (13.8%). |
| Which roles stand out? | Sales Representatives leave most often: 33 of 83 (39.8%). |
| Does age matter? | The rate is highest among those aged 18-25 (35.8%) and lowest among those aged 36-45 (9.2%). |
| Does pay matter? | 21.8% of the lowest salary band (up to 5k) left, against 3.8% of the highest (15k+). |
| Does overtime matter? | 30.5% of those working overtime left, against 10.4% of those who did not. |

These are associations in one dataset. They do not prove that any factor causes people to leave.

## What is in this repository

| File | Contents |
|---|---|
| [HR Data.pbix](HR%20Data/HR%20Data.pbix) | The interactive report. Open it in Power BI Desktop. |
| [HR Data.pdf](HR%20Data/HR%20Data.pdf) | A one-page preview, filtered to Sales. No Power BI needed. |
| [HR_Analytics.csv](HR%20Data/HR_Analytics.csv) | The data: 38 columns, one row per employee. |
| [HR Data.xlsx](HR%20Data/HR%20Data.xlsx) | Supporting Excel workbook. |

The CSV has 1,480 rows because 10 employee IDs appear twice. The findings above count each employee once.

## Tools

Power BI Desktop, Excel

[Original data source](https://drive.google.com/drive/folders/18mQalCEyZypeV8TJeP3SME_R6qsCS2Og)
