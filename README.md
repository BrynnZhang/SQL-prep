# SQL-prep
SQL Guidebook inspired from class exercises/ leetcode/ interview 


## **📌 Overview**

This project serves as a comprehensive SQL learning and demonstration notebook using the Chinook database. It is structured in a LeetCode-style problem format, with each section designed to help you master core SQL concepts through real-world use cases.

The guide systematically progresses from beginner concepts to advanced SQL techniques—making it suitable for academic submission, interview preparation, or portfolio showcasing.


## **🎯 Objectives**
- Practice SQL queries in a Jupyter Notebook environment

- Use runnable SQL with visible output for transparency

- Demonstrate mastery across:

    - Data retrieval & filtering

    - Aggregation & grouping

    - Table relationships via joins

    - Data classification using CASE WHEN

    - Window functions (ranking, partitioning, lag/lead)

    - Common Table Expressions (CTEs)

    - Advanced SQL functions (String, Date, COALESCE, UNION, etc.)


## **🛠️ Setup Instructions**##

1. Prerequisites

- Python 3.8+

- SQLite installed (comes pre-installed with Python)

- Jupyter Notebook / VS Code with Python extensions

2. Install and Load packages

```
%load_ext sql
%sql sqlite:///Chinook.db
#pip install prettytable==2.5.0(downgraded version to avoid compatibility issues)
```


## **📂 Notebook Structure** ## 
| Section | Topic               | SQL Feature                                               | Description                       |
|--------:|---------------------|-----------------------------------------------------------|-----------------------------------|
| 1       | Table Creation      | `CREATE`, `INSERT`, `UPDATE`                              | Custom `VipCustomers` table       |
| 2       | Basic Queries       | `SELECT`, `WHERE`, `ORDER BY`, `LIMIT`                    | Foundational retrieval queries    |
| 3       | Aggregations        | `COUNT`, `SUM`, `AVG`, `MAX`, `MIN`                       | Insights from numeric data        |
| 4       | Grouping            | `GROUP BY`, `HAVING`                                      | Aggregate results with conditions |
| 5       | Joins               | `INNER`, `LEFT`, `RIGHT (simulated)`, `FULL (UNION)`      | Understanding table relationships |
| 6       | Data Transformation | `CASE WHEN`                                               | Categorization and data labeling  |
| 7       | Window Functions    | `ROW_NUMBER`, `RANK`, `LEAD`, `LAG`, `PARTITION BY`       | Advanced ranking and analytics    |
| 8       | Common Table Expressions (CTEs) | `WITH`                                        | Step-by-step modular SQL          |
| 9       | Advanced Features   | `COALESCE`, `UNION`, `Date Functions`, `String Functions` | Beyond classroom learning         |





