Employee & Organizational Data Analytics (SQL)

This repository features an advanced SQL workflow that moves beyond database administration into data-driven decision-making. The script simulates a corporate environment, populating it with realistic datasets to perform complex queries, aggregations, and multi-table joins.

1. Data Aggregation & Grouping
   
Salary Analysis: Calculating total payroll, minimum age, and identifying the highest earners per geographic location.

Role-Specific Metrics: Using LIKE operators and AVG() to calculate the average salary specifically for "Analyst" roles.

Conditional Filtering: Utilizing HAVING clauses to filter departments with low headcount or locations where the average age of female employees is under 30.

2. Advanced Joins
   
The script utilizes various join types to merge disparate data sources:

Inner Joins: Connecting employees to their specific departments and locations.

Left Joins: Identifying all departments, including those that may not currently have assigned employees.

Right Joins: Ensuring all geographic locations are represented in the output, regardless of staff presence.

3. Data Cleansing & Transformation
   
Handling Nulls: Dynamically updating records to replace missing designation values with specific job titles.

Sorting & Ranking: Using ORDER BY and LIMIT to identify the first five hires of a specific calendar year (2018).

Date Manipulation: Extracting the year from hire_date to perform time-series analysis.
