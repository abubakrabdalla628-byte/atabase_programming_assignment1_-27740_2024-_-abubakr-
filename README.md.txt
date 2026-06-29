# Database Programming Assignment 1

## Project Title
Sales Management System


## Description
This project demonstrates advanced SQL programming using:

- Common Table Expressions (CTEs)
- SQL Window Functions


## Database Tables

### Customers
- customer_id (Primary Key)
- customer_name
- city


### Products
- product_id (Primary Key)
- product_name
- price


### Sales
- sale_id (Primary Key)
- customer_id (Foreign Key)
- product_id (Foreign Key)
- quantity
- sale_date


## CTE Implementations

1. Simple CTE
2. Multiple CTEs
3. Recursive CTE
4. CTE with Aggregation
5. CTE with JOIN


## Window Functions

### Ranking Functions
- ROW_NUMBER()
- RANK()
- DENSE_RANK()
- PERCENT_RANK()


### Aggregate Window Functions
- SUM() OVER()
- AVG() OVER()
- MIN() OVER()
- MAX() OVER()


### Navigation Functions
- LAG()
- LEAD()


### Distribution Functions
- NTILE()
- CUME_DIST()


## Author

Your Name