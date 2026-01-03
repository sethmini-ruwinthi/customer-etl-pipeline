# Customer Data ETL Pipeline

This project demonstrates a complete **Extract, Transform, Load (ETL)** pipeline using Python and MySQL. It automates the process of taking raw customer demographic data, cleaning it for consistency, and loading it into a structured database for analytical use.

## Project Overview

The pipeline processes a dataset of 2,000 customers. It handles common data engineering tasks such as schema creation, data type mapping, and handling missing information to ensure the data is "query-ready."

### Key Features:
* **Automated Data Cleaning**: Uses Pandas to standardize naming conventions and handle null values.
* **Feature Engineering**: Implements conditional logic to categorize customers into age groups (Young, Adult, Senior).
* **Database Integration**: Connects to a MySQL server to dynamically create databases and tables.
* **Batch Loading**: Efficiently iterates through the dataset to populate the SQL table.

## Technology Stack
* **Language**: Python 3.12
* **Libraries**: 
    * `Pandas` (Data Manipulation)
    * `mysql-connector-python` (Database Connectivity)
    * `SQLAlchemy` (SQL Toolkit)
* **Database**: MySQL

## ETL Process Details

### 1. Extract
* Raw data is extracted from a local `Customers.csv` file.
* Initial exploration is performed using `.head()`, `.shape()`, and `.dtypes` to understand the data structure.

### 2. Transform
* **Standardization**: Renamed columns to `snake_case` (e.g., `Annual Income ($)` to `annual_income`) for SQL compatibility.
* **Handling Missing Values**: Detected 35 null values in the `Profession` column and filled them with "Unknown".
* **Categorization**: Created an `age_group` column using a SQL `CASE` statement to segment the audience.

### 3. Load
* Established a connection to a MySQL instance on `localhost`.
* Created a database `my_new_db` and a structured `customers` table with appropriate data types.
* Executed a commit to ensure all records were saved permanently to the database.

## Project Structure
* `shop_customer_query.ipynb`: The primary Jupyter Notebook containing the Python ETL code.
* `Customers.csv`: The source dataset.
* `README.md`: Project documentation.

---
*Note: This project was developed as part of a data engineering portfolio to demonstrate proficiency in Python-to-SQL workflows.*
