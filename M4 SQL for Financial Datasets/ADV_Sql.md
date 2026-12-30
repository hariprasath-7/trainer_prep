1) common table expression (CTE) ?
    -is a temporary result set that can be referenced within a SELECT, INSERT, UPDATE, or DELETE statement. It is defined using the WITH clause and can be used to simplify complex queries by breaking them down into smaller, more manageable parts. CTEs can also be recursive, allowing for hierarchical data processing.

2) what is window functions ?
    -Window functions in SQL are used to perform calculations across a set of table rows that are related to the current row. They allow for advanced analytics and reporting by providing the ability to compute running totals, moving averages, rankings, and other calculations without collapsing the result set. Window functions are defined using the OVER() clause, which specifies the partitioning and ordering of the data.

3) what is row_number() ?
    -The ROW_NUMBER() function in SQL assigns a unique sequential integer to rows within a partition of a result set. It is often used for pagination, ranking, and identifying specific rows in a dataset. The numbering starts at 1 for the first row in each partition and increments by 1 for each subsequent row.

4) what is Rank ?
    -The RANK() function in SQL assigns a unique rank to each row within a partition of a result set based on the specified order. Rows with equal values receive the same rank, and the next rank is incremented by the number of tied rows. This function is useful for ranking data while accounting for ties.

5) what is LAG?
    -The LAG() function in SQL is a window function that allows you to access data from a previous row in the same result set without the need for a self-join. It is commonly used for comparing values between rows, calculating differences, or analyzing trends over time. The LAG() function takes an optional offset parameter to specify how many rows back to look.

6) what is Lead?
    -The LEAD() function in sql is a window function that allows you to access data from a subsequent row in the same result set without the need for a self-join. It is commonly used for comparing values between rows, calculating differences, or analyzing trends over time. The LEAD() function takes an optional offset parameter to specify how many rows forward to look.

7) what is running Totals ?
    -Running totals in SQL refer to the cumulative sum of a column's values over a specified range of rows. This can be achieved using window functions like SUM() combined with the OVER() clause, allowing you to calculate the total up to the current row while maintaining the individual row values in the result set.

8) what is fiscal?
    -Fiscal refers to financial matters related to government revenue, expenditure, and budgeting. In a business context, it often pertains to the fiscal year, which is a 12-month period used for accounting and financial reporting purposes. The fiscal year may differ from the calendar year and can vary between organizations and countries.

9) what calendar ?
    -A calendar is a system for organizing and measuring time, typically divided into days, weeks, months, and years. In the context of SQL and financial datasets, a calendar may refer to a date dimension table that provides additional information about dates, such as holidays, weekends, fiscal periods, and other relevant attributes that can be used for analysis and reporting.

10) what is date logic ?
    -Date logic in SQL refers to the use of date and time functions, operators, and expressions to manipulate and analyze date-related data. This includes calculating differences between dates, extracting specific components (like year, month, or day), formatting dates, and performing date arithmetic. Date logic is essential for time-based analysis, reporting, and decision-making in financial datasets.

11) what is ageing buckets ?
    -Ageing buckets are a method of categorizing outstanding receivables or payables based on the length of time they have been overdue. In SQL, ageing buckets can be created using CASE statements or conditional logic to group data into predefined time intervals (e.g., 0-30 days, 31-60 days, 61-90 days, etc.). This helps organizations analyze and manage their credit risk and cash flow by identifying overdue accounts and prioritizing collection efforts.

12) what is cohort ?
    -A cohort in SQL refers to a group of users or entities that share a common characteristic or experience within a defined time period. Cohort analysis is often used in business and marketing to track the behavior and performance of specific groups over time. In SQL, cohorts can be created using date functions and grouping techniques to analyze trends, retention rates, and other metrics for different segments of data.

13) what is cohort construction?
    -Cohort construction in SQL involves defining and creating cohorts based on specific criteria, such as the date of user acquisition, first purchase, or any other relevant event. This process typically includes selecting a time frame, identifying the cohort members, and grouping them accordingly. Cohort construction allows for detailed analysis of user behavior, retention, and engagement over time, enabling businesses to make data-driven decisions.

14) what is pivoting in sql?
    -Pivoting in SQL refers to the process of transforming rows into columns, allowing for a more compact and readable representation of data. This is often used for reporting and analysis purposes, where you want to summarize data by aggregating values based on specific categories. The PIVOT operator or conditional aggregation techniques can be used to achieve this transformation.

