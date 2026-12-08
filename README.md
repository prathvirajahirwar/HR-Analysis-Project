# HR Analytics Project

An end-to-end HR analytics project: a raw employee dataset is cleaned with **Python (pandas)**, loaded into a **MySQL** database, and analyzed with **SQL** to answer questions about salary, diversity, performance, absences and employee turnover.

> Full write-up with charts: [`HR_Analytics_Project_Report.pdf`](HR_Analytics_Project_Report.pdf)

## Repository Contents

| File | Type | Description |
|------|------|-------------|
| `HRDataset_v14.csv` | Raw data | Original dataset: 311 employees, 36 columns |
| `HR_Data_Cleaning.ipynb` | Notebook | Python steps that turn the raw file into the clean file |
| `HR_Employee_Cleaned_Data.csv` | Clean data | Cleaned dataset: 311 employees, 29 columns |
| `HR_Analytics.sql` | SQL script | Creates the database and table, imports the clean CSV, runs the analysis queries |
| `HR_Analytics_Project_Report.pdf` | Report | Findings, charts and recommendations |
| `README.md` | Documentation | This file |

Suggested folder layout when uploading to GitHub:

```
hr-analytics-project/
├── data/
│   ├── raw/HRDataset_v14.csv
│   └── clean/HR_Employee_Cleaned_Data.csv
├── notebooks/HR_Data_Cleaning.ipynb
├── sql/HR_Analytics.sql
├── report/HR_Analytics_Project_Report.pdf
└── README.md
```

If you move the files, update the file paths inside the notebook and the SQL script.

## Dataset

The raw data is a public HR dataset from Kaggle (*Human Resources Data Set*, file `HRDataset_v14.csv`). Each row is one employee. It covers:

- **Demographics:** sex, marital status, date of birth, citizenship, race, state and zip
- **Job details:** department, position, manager, salary, recruitment source
- **Employment history:** hire date, termination date and reason, employment status
- **Performance:** performance score, engagement survey, satisfaction, special projects, absences, days late

### Data dictionary (cleaned file)

| Column | Description |
|--------|-------------|
| `EmpID` | Unique employee ID (primary key) |
| `Employee_Name` | Employee name (First Last) |
| `Sex` | M / F |
| `MaritalDesc` | Marital status |
| `DeptID` | Department ID |
| `FromDiversityJobFairID` | 1 if hired through a diversity job fair, otherwise 0 |
| `Salary` | Annual salary (USD) |
| `Position` | Job title |
| `State`, `Zip` | Employee location |
| `DOB` | Date of birth |
| `CitizenDesc` | Citizenship status |
| `HispanicLatino` | Yes / No |
| `RaceDesc` | Race / ethnicity |
| `DateofHire` | Hire date |
| `DateofTermination` | Termination date (blank if still employed) |
| `TermReason` | Reason for leaving (`N/A-StillEmployed` for active staff) |
| `EmploymentStatus` | Active, Voluntarily Terminated or Terminated for Cause |
| `Department` | Department name |
| `ManagerName`, `ManagerID` | Employee's manager |
| `RecruitmentSource` | How the employee was hired |
| `PerformanceScore` | Exceeds, Fully Meets, Needs Improvement or PIP |
| `EngagementSurvey` | Engagement score |
| `EmpSatisfaction` | Satisfaction rating (1 to 5) |
| `SpecialProjectsCount` | Number of special projects |
| `LastPerformanceReview_Date` | Date of last review |
| `DaysLateLast30` | Days late in the last 30 days |
| `Absences` | Number of absences |

## Data Cleaning Summary

Done in `HR_Data_Cleaning.ipynb`:

1. **Missing values:** 207 blank `DateofTermination` values kept (active employees). 8 missing `ManagerID` values filled with `39`, the ID used for the same manager (Webster Butler) elsewhere in the data.
2. **Data types:** `ManagerID` converted to integer; the four date columns converted to datetime.
3. **Names:** reformatted from "Last, First" to "First Last".
4. **Redundant columns dropped:** `MarriedID`, `MaritalStatusID`, `GenderID`, `Termd`, `PerfScoreID`, `EmpStatusID`, `PositionID`.
5. **Columns reordered** and saved as `HR_Employee_Cleaned_Data.csv`.

No rows were removed (311 before and after).

## How to Run

### 1. Cleaning notebook

```bash
pip install pandas jupyter
jupyter notebook HR_Data_Cleaning.ipynb
```

Run all cells with `HRDataset_v14.csv` in the same folder. The last cell writes `HR_Employee_Cleaned_Data.csv`.

### 2. SQL analysis (MySQL 8.0+)

1. Copy `HR_Employee_Cleaned_Data.csv` to a folder MySQL is allowed to read from (see `SHOW VARIABLES LIKE 'secure_file_priv';`).
2. In `HR_Analytics.sql`, change the path in the `LOAD DATA INFILE` statement to match that location.
3. Run the script in MySQL Workbench or the command line.

The script creates the database `HR_Employee_DB` and the table `HR_Employee`, imports the data, and runs the queries below.

## SQL Queries Included

| # | Question |
|---|----------|
| 1 | Average salary by department |
| 2 | Number of employees hired through a diversity job fair |
| 3 | Employees hired in 2012 |
| 4 | Employees per race / ethnicity |
| 5 | Male and female headcount |
| 6 | Employees per performance score |
| 7 | Employees rated Needs Improvement or PIP |
| 8 | Top 5 active low performers by absences |
| 9 | Top 3 highest-paid employees in each department (CTE + `DENSE_RANK`) |
| 10 | Termination reasons by employment status |

## Key Findings

- **33.4%** of employees (104 of 311) have left; 88 voluntarily and 16 for cause.
- Average salary ranges from about **USD 59,954 (Production)** to **USD 97,065 (IT/IS)**.
- **Production** holds 67% of employees and has the highest turnover (40%).
- Engagement falls with performance: **4.48** for Exceeds vs **2.22** for PIP.
- Employee Referral and Website hires are the most likely to stay; Google Search hires are the least.
- Top reasons for leaving: another position, unhappiness, more money.

See the report for charts, methodology notes and recommendations.

## Known Limitations

- Some text columns still contain extra spaces (`Department`, `Sex`, `Employee_Name`); add `.str.strip()` in the notebook to fix.
- `Zip` was read as a number, so leading zeros are lost (01960 appears as 1960).
- Gender pay and recruitment-source comparisons are simple averages and do not control for role, seniority or hire date.

## Tools Used

Python (pandas), Jupyter Notebook, MySQL, SQL (CTEs and window functions)

## Author

**[Your Name]** | [LinkedIn / GitHub link]

## Data Source & Credits

Raw dataset: *Human Resources Data Set* on Kaggle. Please credit the original dataset authors and add a link to the Kaggle page when you publish.
