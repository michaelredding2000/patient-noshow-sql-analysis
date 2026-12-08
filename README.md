# Patient No-Show Root-Cause Analysis (SQL Project)

**Type:** Independent Portfolio Project
**Timeline:** February 2026 to March 2026
**Tools:** PostgreSQL, pgAdmin, MS Word
**Dataset:** [Kaggle Medical Appointment No-Shows](https://www.kaggle.com/datasets/joniarroba/noshowappointments), 110,527 rows

---

## Project Overview

This project analyzes a real-world public dataset of 110,527 medical appointments in Brazil to identify the root causes of patient no-shows. Using PostgreSQL, I wrote 12 analytical queries to segment no-show rates across patient demographics, scheduling behavior, and geography, then delivered a written findings report with actionable recommendations.

---

## Key Findings

| Finding | Detail |
|---|---|
| Overall no-show rate | **20.19%** (22,319 of 110,527 appointments) |
| Strongest driver: lead time | Appointments booked **15+ days out** were missed **32 to 33%** of the time, about **7x** the same-day rate (4.65%) |
| Age | 18 to 34 year olds had the highest no-show rate (23.98%); patients 55+ were the most reliable |
| SMS data quality issue | SMS-reminded patients showed a *higher* no-show rate (**27.6%** vs. 16.7%). All SMS records were logged before the appointment, so the field likely reflects reminder-program enrollment rather than actual delivery. It can't be trusted for prediction until the logging is fixed |
| Top 5 no-show neighbourhoods | Identified and ranked in the findings report (Santos Dumont highest at 28.92%) |

**Recommendation:** same-day confirmation calls for appointments booked 15+ days out.

---

## Repository Structure

```
patient-noshow-sql-analysis/
├── sql/
│   ├── 01_create_schema.sql
│   ├── 02_load_data.sql
│   ├── 03_exploratory_queries.sql
│   └── 04_12_analysis_queries.sql
├── docs/
│   └── findings_report.md
└── README.md
```

---

## How to Reproduce

1. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/joniarroba/noshowappointments)
2. Install PostgreSQL and pgAdmin
3. Run `sql/01_create_schema.sql` to create the table
4. Follow the instructions in `sql/02_load_data.sql` to import the CSV
5. Run the queries in order to reproduce all findings

---

## Skills Demonstrated

- SQL: WHERE, GROUP BY, HAVING, CASE, JOIN, CTEs, subqueries
- Data quality analysis and anomaly detection
- Business findings documentation
- Root-cause analysis methodology
