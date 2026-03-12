1)Project Overview



The objective of this project is to design and implement a production-ready end-to-end ETL pipeline that processes real estate house price data from a raw CSV dataset, performs data cleaning and transformation, loads it into a SQL database, and enables automated reporting and monitoring.



Pipeline Components





1\) Extraction Layer



Reads raw house price dataset from CSV

Handles schema consistency

Logs extraction status



2)Transformation Layer

Removes duplicates

Handles missing values (median imputation)

Standardizes column names

Converts data types



Creates new feature:



price\_per\_sqft = saleprice / grlivarea

3\) Data Validation



Ensures no negative sale prices

Confirms no null values remain

Verifies schema integrity



4)Load Layer



Loads clean data into PostgreSQL

Supports automated table creation

Enables SQL-based analytics



5)Orchestration



Automated daily scheduling using Apache Airflow

Retry mechanism for failures

Logging for monitoring



===============================================================================

2)Setup Instructions

Prerequisites

Ensure the following are installed:

Python 3.9 or higher



PostgreSQL



pip



(Optional) Apache Airflow for automation



Clone the Repository

Create and Activate Virtual Environment (Recommended)

Install Required Packages

Setup PostgreSQL Database

Configure Database Credentials

Add Dataset

Run the Pipeline

Verify Data in PostgreSQL

(Optional) Setup Apache Airflow for Automation





==========================================================================

3)Code Structure-



1)main.py – Pipeline Orchestrator

-------------------------------

Acts as the entry point

Calls all ETL modules in order:

Extract → Transform → Validate → Load

Handles logging and execution flow



2)scripts/extract.py – Extraction Layer

---------------------------------------

Responsibility:

Reads raw CSV dataset

Handles file loading errors

Logs extraction status



---------------------------------------------



3)scripts/transform.py – Transformation Layer

----------------------------------------------

Responsibilities:



Remove duplicates

Handle missing values

Convert data types

Standardize column names

Create new features (price\_per\_sqft)



This file contains all business logic \& feature engineering.



-------------------------------------------------------------------------

4)scripts/validation.py – Data Quality Layer

----------------------------------------------

Responsibilities:

-----------------

Ensure no negative sale prices

Confirm no null values remain

Validate dataset integrity

Prevents bad data from entering the database.

-----------------------------------------------------------------------



5)scripts/load.py – Load Layer

&nbsp;------------------------------

Responsibilities:

-------------------

Connect to PostgreSQL using SQLAlchemy

Insert data into table

Auto-create table if not exists



Encapsulates all database logic.



-------------------------------------------------------------------------

6)config/config.py – Configuration Layer



Separates:



Credentials

File paths

Table names



This improves security and flexibility.



------------------------------------------------------------------------

7)dags/house\_price\_dag.py – Airflow Orchestration



Defines DAG structure

Schedules daily execution

Handles retries

Enables monitoring via Airflow UI



This makes the pipeline fully automated.



------------------------------------------------------------------------



4)Visual Documentation

------------------------



Project Architecture Diagram

&nbsp;  Raw CSV Dataset

&nbsp;       ↓

Extraction (Python - Pandas)

&nbsp;       ↓

Transformation (Cleaning + Feature Engineering)

&nbsp;       ↓

Validation (Data Quality Checks)

&nbsp;       ↓

Load (PostgreSQL Database)

&nbsp;       ↓

Orchestration (Apache Airflow)

&nbsp;       ↓

Reporting (Power BI / SQL Analytics)





2)Pipeline Execution (Terminal Output)



What This Shows



Successful pipeline execution

Validation confirmation

Data loading confirmation

Logging activity



3)PostgreSQL Database Table



Table auto-created by pipeline

Cleaned structured dataset

Derived column price\_per\_sqft

Ready for analytics queries



4)Apache Airflow DAG (Automation)

What This Demonstrates



Scheduled pipeline

Task dependencies

Successful execution (green nodes)

Retry mechanism



5)Business Intelligence Dashboard (Power BI)

Sample Dashboard Insights

Average Sale Price

Price Trends

Neighborhood Comparisons

Price per Square Foot

Distribution of Sale Prices



===========================================================================





5)Technical Details-=



1\) Project Architecture



The project follows a modular ETL pipeline architecture, where each stage of the data pipeline is separated into independent scripts to improve maintainability, scalability, and debugging.



Data Source (CSV)

&nbsp;     ↓

Data Extraction

&nbsp;     ↓

Data Validation

&nbsp;     ↓

Data Transformation

&nbsp;     ↓

Data Loading (SQL Database)

&nbsp;     ↓

Workflow Automation (Airflow DAG)



============================================================================

2)Technology Stack



| Technology       | Purpose                              |

| ---------------- | ------------------------------------ |

| Python           | Core programming language            |

| Pandas           | Data manipulation and cleaning       |

| NumPy            | Numerical operations                 |

| SQLAlchemy       | Database connection and data loading |

| SQLite           | Relational database storage          |

| Apache Airflow   | Workflow orchestration               |

| Jupyter Notebook | Data exploration and testing         |



===========================================================================



3)Data Extraction Layer



The extraction module reads the raw dataset from the data directory.



Implementation



\*Uses Pandas read\_csv()



\*Includes error handling for file loading issues



===========================================================================4) Data Validation Layer



* Validation ensures that the pipeline processes correct and usable data.
* Validation Checks
* Dataset existence check
* Empty dataset check
* Column structure validation



========================================================================

5\. Data Transformation Layer



The transformation stage performs data preprocessing and feature engineering.



Data Cleaning Operations



* Removing duplicate rows
* Handling missing values
* Standardizing column names

======================================================================



6\. Data Loading Layer



The processed dataset is stored in a relational database.



Database Used

-------------

SQLite



Connection Method

---------------------

SQLAlchemy ORM engine



=======================================================================



7\. Workflow Orchestration



The pipeline is automated using Apache Airflow.

======================================================================



8\. Logging System



Pipeline logs are stored in the logs/ directory.

=======================================================================



9\. Error Handling



The pipeline implements exception handling to ensure reliability.

=======================================================================

10\. Performance Optimization



Several optimizations improve pipeline performance.



========================================================================

11\. Scalability Considerations



Although the current pipeline uses CSV files and SQLite, it can easily scale to production systems

=====================================================================

Project Workflow Summary

Raw Dataset

&nbsp;    ↓

Extract (Pandas)

&nbsp;    ↓

Validate Dataset

&nbsp;    ↓

Clean \& Transform Data

&nbsp;    ↓

Feature Engineering

&nbsp;    ↓

Load into SQL Database

&nbsp;    ↓

Automated Execution via Airflow



===========================================================================

6)Testing Evidence

&nbsp;  ---------------



1\. Test Environment



The pipeline was tested in the following environment:



2\. Unit Testing of Pipeline Modules



Each pipeline module was tested independently to ensure correct functionality.



2.1 Extract Module Testing

2.2 Validation Module Testing

2.3 Transformation Module Testing

2.4 Load Module Testing



3.End-to-End Pipeline Testing

The entire ETL pipeline was tested using the main pipeline script.



4\. Database Validation



After pipeline execution, the database was checked to ensure the data was successfully stored.



5\. Airflow DAG Testing



The Airflow DAG was executed manually to verify automated pipeline scheduling.



6\. Data Quality Checks



Additional checks were performed to ensure data quality.





7\. Test Summary

Test Type	-Result

Extract Module Test	-Passed

Validation Module Test	-Passed

Transformation Module Test	-Passed

Load Module Test	-Passed

End-to-End Pipeline Test-Passed

Database Verification-Passed

Airflow DAG Execution	-assed







