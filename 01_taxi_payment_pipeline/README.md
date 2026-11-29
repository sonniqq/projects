# Taxi Payment Analytics & Data Pipeline
## Project Overview

In this project, I developed an automated data pipeline for processing and analyzing taxi trip transactions. My main goal was to build a data mart that aggregates key financial and operational metrics by payment type.

The resulting data mart can serve as a data source for financial reporting, business performance monitoring, and analytical dashboards.

## Dataset

The `taxi_data` dataset contains information about taxi trips, including:

- `taxi_id` — driver ID;
- `trip_start_timestamp` — trip start time;
- `trip_end_timestamp` — trip end time;
- `trip_seconds` — trip duration in seconds;
- `trip_miles` — trip distance in miles;
- `fare` — trip fare;
- `tips` — tip amount;
- `trip_total` — total transaction amount, including fare, tips, and fees;
- `payment_type` — payment method.

## Project Objectives

- Automate taxi transaction data processing.
- Aggregate financial and operational metrics by payment method.
- Build a structured data mart in ClickHouse.
- Automate daily data updates using Apache Airflow.
- Prepare data for further business analysis and visualization.

## Project Workflow

### 1. Data Processing and Aggregation

I developed a PySpark script to process taxi trip data and calculate the following metrics for each payment method:

- Total number of trips;
- Average trip fare;
- Average tip amount;
- Total transaction revenue.

### 2. Data Storage

I created the `taxi_payment_summary` data mart and configured data transfer to ClickHouse using a JDBC driver.

### 3. Pipeline Automation

I developed an Apache Airflow DAG to automate the entire workflow on a daily basis. The pipeline:

- Checks for new data files in S3 storage;
- Triggers the Spark processing task once the required data is available;
- Updates the resulting data mart.

## Technologies and Tools

- **Python** — pipeline development;
- **PySpark** — distributed data processing and aggregation;
- **SQL** — database operations;
- **Apache Spark** — data processing engine;
- **Apache Airflow** — workflow orchestration and automation;
- **ClickHouse** — analytical database;
- **S3** — data storage;
- **JDBC** — database connectivity.

## Results

I built an automated data pipeline that eliminates the need for manual daily data processing and provides a regularly updated data mart for financial and operational analytics.

The project demonstrates my skills in data processing, ETL pipeline development, database integration, and workflow automation.

## Repository Notes

The notebook contains the implementation and saved execution results. Database credentials have been removed for security reasons. Running the pipeline requires access to the corresponding infrastructure.
