# Databricks

Databricks is a widely used **Spark-based platform** for building and managing data engineering and analytics solutions.

## Key Components

Some of the major components of the Databricks platform are:

* **Delta Lake**
* **Unity Catalog**
* **Lakeflow Jobs**
* **Dashboards**
* **Genie**

## Databricks and Apache Spark

* Databricks is **cloud-independent**, meaning it can run on major cloud platforms such as AWS, Azure, and Google Cloud.
* Databricks is built around **Apache Spark**, an open-source distributed computing engine used for large-scale data processing and machine learning.
* Apache Spark supports **in-memory processing**, which can make data processing faster by keeping intermediate data in memory instead of repeatedly reading and writing to disk.
* Databricks was founded by the original creators of Apache Spark. Initially, it provided easier ways to manage and use Spark, and it has since evolved into a broader data and AI platform.

## Databricks Platform UI Components

The Databricks workspace UI is organized into different sections based on the type of work being performed, such as:

* **General**
* **SQL**
* **Data Engineering**
* **AI/ML**

The **General** section includes commonly used components such as:

* **Workspace** – used to organize notebooks, files, and other workspace objects.
* **Catalog** – used to discover and manage data assets through Unity Catalog.
* **Jobs & Pipelines** – used to create and monitor data processing workflows.
* **Compute** – used to create and manage compute resources for running workloads.
* **Databricks Assistant** – Databricks' built-in AI assistant that can help with tasks such as writing and understanding code and working with data.


## Components of Databricks :
* **Clusters** → A group of compute resources used to run Spark workloads.
* **Workspace** → A centralized environment for managing notebooks, files, queries, dashboards and other Databricks resources.
* **Notebook** → An interactive environment for writing and executing SQL, Python, Scala or R code.
* **Administration Controls** → Controls for managing users, groups, permissions, security and workspace settings.
* **Optimized Spark Engine / Databricks Runtime** → A Databricks-optimized runtime for executing Apache Spark workloads with improved performance and capabilities.
* **Photon** → A native vectorized query engine designed to accelerate SQL and DataFrame workloads.
* **Unity Catalog** → A centralized governance layer for managing data access, permissions, metadata and lineage.
* **Delta Lake** → An open-source storage layer that provides ACID transactions, schema enforcement, time travel and reliability on data lakes.
* **Delta Live Tables (DLT)** → A framework for building, managing and monitoring reliable data pipelines with built-in data quality features.
*   **Current name**: Lakeflow Declarative Pipelines.
* **Workflows / Jobs** → A workflow orchestration system used to schedule and execute jobs, notebooks and pipelines with dependencies.
* **SQL Warehouse** → A compute resource optimized for SQL queries, analytics and BI workloads.
* **MLflow** → An open-source platform for managing the machine-learning lifecycle, including experiment tracking, model management and deployment.
* **Databricks IQ** → A set of AI-powered capabilities that helps users interact with data, generate SQL/code and work within the Databricks platform.

## Data Architecture

* **Control Pane** - handles backend infra. user interface (UI), Compute Orchestation, Unity catalog, Queries and code
* **Compute Pane** - data processing takes place here. 
    1. Classic compute : customer managed compute - we configure and manage clusters
    2. Serverless : Databricks manages the compute for you

Databricks-managed
 - Control Plane
 - Serverless Compute

Your Cloud Account / Subscription
 - Classic Compute / Clusters
 - Cloud Storage (S3/GCS etc.,)


## **Please refer to the individual `.md` files for detailed information on specific concepts.**
