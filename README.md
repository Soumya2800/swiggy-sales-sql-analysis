# Swiggy Sales SQL Analysis

 Project Overview

This project is an end-to-end SQL data analysis case study based on a Swiggy-style food delivery dataset. The goal was to clean raw data, build a structured analytical model, and generate business insights using SQL Server.

1. Dataset

The dataset contains food delivery records with the following fields:

* State
* City
* Order Date
* Restaurant Name
* Location
* Category
* Dish Name
* Price (INR)
* Rating
* Rating Count

Source format: CSV

2. Tools Used

* SQL Server
* SQL Server Management Studio (SSMS 2022)
* T-SQL
* Excel / CSV Dataset

3. Project Workflow

 # 1. Data Cleaning & Validation

Performed quality checks on the raw dataset:

* Null value checks
* Blank / empty string checks
* Duplicate row detection
* Duplicate removal using `ROW_NUMBER()` and CTE

 # 2. Data Modeling (Star Schema)

Designed a star schema for reporting and analytics.

 # Dimension Tables

* `dim_date`
* `dim_location`
* `dim_restaurant`
* `dim_category`
* `dim_dish`

 #  Fact Table

* `fact_swiggy_orders`

 # 3. ETL Process

Loaded cleaned source data into dimension tables and populated the fact table using key-based joins.

 # SQL Skills Demonstrated

* Joins
* CTEs
* `ROW_NUMBER()`
* Aggregate Functions
* `CASE WHEN`
* `GROUP BY`
* `ORDER BY`
* Data Cleaning
* Star Schema Design
* ETL Logic

 # 4. KPIs Developed

* Total Orders
* Total Revenue
* Average Dish Price
* Average Rating

 # Business Analysis Performed

 # 5. Date Analysis

* Monthly order trends
* Quarterly trends
* Yearly trends
* Day-of-week ordering patterns

 # Location Analysis

* Top 10 cities by order volume
* State-wise contribution

 # Food Performance

* Top restaurants by revenue
* Top categories
* Most ordered dishes
* Cuisine orders vs average ratings

 # Customer Spend Analysis

Order distribution across price ranges:

* Under 100
* 100–199
* 200–299
* 300–499
* 500+

 # Ratings Analysis

* Distribution of ratings from 1 to 5

4. Files Included

* `swiggy_analysis.sql` – Complete SQL project code
* `Swiggy_Data.csv` – Source dataset
* `Swiggy_SQL_Project_Report.pdf` – Project report with query outputs

5. Key Outcome

This project demonstrates how raw transactional data can be transformed into a reporting-ready analytical model using SQL.

6. Acknowledgment

This project was completed as a guided learning exercise inspired by a public SQL tutorial, with full hands-on implementation, execution, and independent documentation.
