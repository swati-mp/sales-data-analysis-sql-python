# Task 7 – Basic Sales Summary using SQLite & Python

## Objective
To connect Python with SQLite database, run SQL queries, and visualize sales data.

## Tools Used
- Python
- sqlite3
- pandas
- matplotlib
- SQLite

## Steps Performed
1. Created SQLite database (sales_data.db)
2. Created sales table
3. Inserted sample data
4. Ran SQL query using GROUP BY
5. Calculated total quantity and revenue
6. Displayed results using print()
7. Created bar chart using matplotlib

## SQL Query Used
SELECT product,
       SUM(quantity) AS total_quantity,
       SUM(quantity * price) AS total_revenue
FROM sales
GROUP BY product;

## Outcome
- Learned to connect Python with SQLite
- Performed basic SQL aggregation
- Imported SQL results into pandas
- Created simple sales visualization

## Author
**Swati M Patil**