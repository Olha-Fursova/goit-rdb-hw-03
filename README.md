# SQL Queries – Products and Shippers

## Description

This project demonstrates basic SQL queries for retrieving and analyzing data from a relational database using MySQL Workbench.

The tasks involve selecting data from tables, using aggregate functions, filtering records, sorting results, and grouping data.

The database contains two main tables used in this assignment:

- products – stores information about products

- shippers – stores information about shipping companies

## Tasks

### 1. Selecting Data from Tables

The first task demonstrates basic **SELECT queries**.

This task introduces the basic syntax for retrieving data from database tables.

### 2. Using Aggregate Functions

The second task calculates statistical values for the price column in the products table. 

Aggregate functions used: **AVG**, **MAX**, **MIN**.

These functions help analyze numerical data stored in the database.

### 3. Selecting Unique Values and Sorting

The third task retrieves unique combinations of category_id and price from the products table.

Functions used: **DISTINCT**, **ORDER BY**, **LIMIT**.

### 4. Filtering Data with Conditions

The fourth task counts the number of products whose **price is between 20 and 100**.

Functions used: **COUNT**, **WHERE**.

### 5. Grouping Data by Supplier

The final task calculates the number of products and the average price for each supplier.

Functions used: **COUNT**, **AVG**, **GROUP BY**.

## Result

By completing these tasks, the project demonstrates fundamental SQL concepts, including: SELECT, WHERE, AVG, MIN, MAX, COUNT, GROUP BY, ORDER BY.

These operations represent the core functionality used when working with relational databases in MySQL.

## Database Structure

**products**

* id (INT, Primary Key)
* name (VARCHAR)
* supplier_id (INT)
* category_id (INT)
* unit (VARCHAR)
* price (DECIMAL)

**shippers**

* id (INT, Primary Key)
* name (VARCHAR)
* phone (VARCHAR)