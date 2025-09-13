# 'Little' Big Data Engineering Project  

Welcome to this repository! This project demonstrates the design and implementation of a data engineering pipeline. The goal is to simulate a real-world scenario by building an ETL workflow leveraging **Python, SQL, Apache Airflow, and Spark**, with AWS S3 serving as the data lake.  

---

## Problem Statement  

The retail industry is rapidly shifting toward digital platforms. While e-commerce giants dominate the online space, traditional retail stores face ongoing challenges. To remain competitive, many retailers must adopt **omni-channel strategies**, particularly those with a large physical footprint or strong partnerships in brick-and-mortar retail.  

This project focuses on analyzing **delivery performance at scale** using real-world retail data. The main objective from a data engineering perspective is to create a reliable foundation for **analytics, modeling, and reporting**.  

The solution involves developing ETL jobs to:  
- Extract raw data from AWS S3  
- Transform it using Spark and Spark SQL  
- Load the cleaned datasets back into S3 for further analytics and daily reporting.  

---

## Dataset  

The dataset comes from the Brazilian e-commerce company **Olist**, available on [Kaggle](https://www.kaggle.com/olistbr/brazilian-ecommerce). It consists of multiple CSV tables packaged in a ZIP file. Together, these tables provide information about **orders, products, sellers, customers, and delivery timelines**.  

---

## Methodology  

### 1. Build a Mock Data Lake on AWS S3  
An S3 bucket is configured to act as a **production-like data lake**. Using the Python library **boto3**, data is uploaded, downloaded, and managed programmatically. This setup mirrors how large organizations handle raw data storage and retrieval in production environments.  

### 2. Explore Delivery Performance  
Exploratory Data Analysis (EDA) is performed to understand the dataset and identify late deliveries. A key focus is answering:  
**“Which orders/sellers failed to meet Olist’s delivery-to-carrier deadlines?”**  

This step demonstrates the importance of communication between **data engineers and stakeholders** (e.g., analysts, data scientists, and business managers). While data engineers design the pipelines, understanding data quirks and business rules requires collaborative analysis.  

EDA is performed in **Jupyter Notebooks** using:  
- Pandas and NumPy for manipulation  
- Visualization tools (Altair, Seaborn, Matplotlib, Plotly)  
- PySpark for handling larger-than-memory datasets  

---

### 3. Orchestrate with Apache Airflow  
Apache Airflow is used to automate and schedule the ETL pipeline. Airflow is installed locally (optionally in Docker for isolation and reproducibility).  

Key DAG steps include:  
1. **Download raw data** from S3 (`s3_download.py`)  
2. **Run a Spark SQL job** that joins tables, filters late shipments, and produces a cleaned dataset (`spark_missed_deadline_job.py`)  
3. **Upload results** back to S3 in a curated folder for analytics (`s3_upload.py`)  

Features of the pipeline:  
- **Dependency management** via `.set_upstream()` ensures steps run in order  
- **Retry handling** in case of failure  
- **Manual triggering** via Airflow UI, with potential to extend into more complex scheduling  

---

## Why Docker for Airflow?  
Running Airflow in a Docker container provides several benefits:  
- Reproducible environments across development, staging, and production  
- Clear documentation of dependencies via Dockerfile  
- Isolation to prevent conflicts between tools  
- Access to pre-built Airflow container templates on DockerHub  

---

## Future Enhancements  
The current implementation runs Spark locally. The next step will be to integrate **AWS EMR** to execute Spark jobs on a distributed cluster, better simulating production-grade big data pipelines.  

---

## Key Resources  
- [Airflow Documentation](https://airflow.apache.org/index.html)  
- [Airflow Quickstart Guide](http://airflow.apache.org/start.html)  
- [ETL Best Practices with Airflow](https://gtoonstra.github.io/etl-with-airflow/index.html)  
- [Developing Workflows with Apache Airflow](http://michal.karzynski.pl/blog/2017/03/19/developing-workflows-with-apache-airflow/)  
- [Getting Started with Airflow Using Docker](https://towardsdatascience.com/getting-started-with-airflow-using-docker-cd8b44dbff98)  

---

## Summary  

This project highlights the fundamentals of **data engineering for retail analytics**:  
- Building and managing a data lake with AWS S3  
- Performing exploratory analysis to answer business questions  
- Automating ETL workflows with Airflow  
- Leveraging Spark for scalable data transformation  

Though simplified, this pipeline demonstrates the power of modern data engineering tools in turning raw, messy data into structured insights ready for analytics.  
