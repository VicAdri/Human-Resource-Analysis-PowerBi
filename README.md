# 👥 Human Resources Workforce Analysis

**MySQL · Power BI**

An analysis of about 22,000 employee records (hires from 2000 to 2020) to understand the company's workforce: who works here, where, for how long, and which departments lose people fastest. Data is cleaned and queried in MySQL; the query results feed a Power BI dashboard.

📜 [1 · Data cleaning (SQL)](sql/01_data_cleaning.sql) · 📜 [2 · Business questions (SQL)](sql/02_business_questions.sql)

---

## Business questions

| # | Question | SQL technique |
|---|---|---|
| 1 | What is the gender breakdown of current employees? | `GROUP BY`, filters |
| 2 | What is the race/ethnicity breakdown? | `GROUP BY` |
| 3 | What is the age distribution, overall and by gender? | `CASE` age bands |
| 4 | How many employees work at headquarters vs. remotely? | `GROUP BY` |
| 5 | What is the average length of employment for terminated employees? | `DATEDIFF`, `AVG` |
| 6 | How does gender vary across departments and job titles? | Two-level `GROUP BY` |
| 7 | What is the distribution of job titles? | `GROUP BY … ORDER BY` |
| 8 | Which department has the highest turnover rate? | Subquery, conditional `SUM(CASE …)` |
| 9 | How are employees distributed by state and city? | `GROUP BY` |
| 10 | How has headcount changed over time (hires vs. terminations)? | Subquery, `YEAR()`, % change |
| 11 | What is the average tenure in each department? | `DATEDIFF`, `AVG` by group |

## Approach

1. **Clean** (`01_data_cleaning.sql`): rename the BOM-prefixed `ï»¿id` column to `emp_id`; convert `birthdate` and `hire_date` from mixed text formats to `DATE`; convert `termdate` (UTC timestamps, blank when still employed) to `DATE`; add an `age` column and check for outliers (under-18 records are excluded from analysis).
2. **Define the population**: a *current employee* is 18 or older and has no termination date, or one that is still in the future.
3. **Answer the 11 questions** (`02_business_questions.sql`), each as one query whose result becomes a dashboard visual.
4. **Visualise** in Power BI.

## Fixes made in this version

- **Current-employee filter.** The dataset contains termination dates in the future (planned exits). The queries used `termdate IS NULL`, which counted those people as already gone. All ten "current employee" filters now use `termdate IS NULL OR termdate > CURDATE()`.
- **Blank termination dates.** Empty strings are now set to `NULL` before the column is converted to `DATE`; the original `!= ' '` check only caught a single space, so the type change could fail.
- Clearer step headers and comments in both scripts.

## Repository structure

```
├── sql/
│   ├── 01_data_cleaning.sql      Create database, clean types, add age
│   └── 02_business_questions.sql Queries for the 11 business questions
└── README.md
```

## Reproduce

1. Create the `hr` table in MySQL 8 by importing the HR dataset CSV (Table Data Import Wizard).
2. Run `sql/01_data_cleaning.sql`, then `sql/02_business_questions.sql`.
3. Connect Power BI to the MySQL database (or to the exported query results) to build the dashboard.

> `age` and the current-employee filter use `CURDATE()`, so results shift slightly depending on the day the queries run.

---

**Victor Adrian**, Data Analyst · [GitHub](https://github.com/VicAdri)
