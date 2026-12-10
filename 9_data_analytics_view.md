## F1 Team Standings – Gold Layer (Data Analytics)

- Created **Driver Standings** and **Constructor Standings** for the F1 project.
- Built both using the Gold layer tables.
- Created SQL views using aggregation, grouping, and window functions to calculate the standings and rankings.
- Joined the required Gold dimension and fact tables to generate the final output.
- **Validation:** Compared the generated driver and constructor standings against the official Formula 1 website. The results matched exactly!

**Refer - /formula1_project/05_analytics**

# Databricks SQL – Introduction

## 1. What is Databricks SQL?

- Databricks SQL helps drive the **data analytics and reporting** part of the Lakehouse platform.
- It is a component of the Databricks Lakehouse platform.
- Used for:
  - Dashboarding and reporting.
  - Ad-hoc analysis (running queries to answer specific questions).
  - Querying data stored in the Lakehouse.
- It provides a SQL-based interface to access and analyse data.

## 2. SQL Warehouse

- SQL Warehouse provides compute specifically for BI, analytics and reporting purposes.
- It executes SQL queries against data stored in the Lakehouse.
- Compute options include: Serverless and provisioned

## 3. Databricks UI – Two Main Sections

**Lakehouse**
- SQL Editor: Write and execute SQL queries.
- Queries
- Query History
- SQL Warehouses

**Analytics**
- Dashboards: Build visual reports using query results.
- Visual Prep
- Alerts: Notify users when predefined conditions are met
- Genie Agents: Ask questions about data using natural language.

## 4. Creating a SQL Warehouse

To create a SQL Warehouse, click **Create** and configure the following:

- **Name:** Give the warehouse a name.
- **Scaling:** Configure how the warehouse scales based on workload.
- **Cluster Size:** Choose the compute size.
- **Type:** Choose Serverless, Pro or Classic.
- **Photon Engine:** All warehouse types use the Photon engine.
- **Tags:** Add tags for identification and cost tracking.
- **Unity Catalog:** Enable or disable Unity Catalog.
- **Spot Instance Policy:** Configure spot instance usage.
- **Channel:** Choose Current or Preview.

## 5. SQL Warehouse – Integrations

We can connect Databricks SQL Warehouse to external tools such as:

- Power BI
- Tableau
- dbt
- Python
- Other BI and analytics tools

This allows external tools to query data stored in Databricks.

## 6. Monitoring and Permissions

- **Monitoring:** We can monitor SQL Warehouse usage and performance.
- **Permissions:** We can configure permissions to control who can access and use the SQL Warehouse.

## 7. SQL Editor

- SQL Editor is used to write and execute SQL queries against data stored in Databricks.
- It is similar to Databricks Notebooks, but primarily designed for writing SQL queries.
- We attach a SQL Warehouse (compute) to the editor and execute our queries.

### SQL Editor vs Notebooks

- **Data Engineers:** Usually prefer Notebooks because they can work with multiple languages such as SQL, Python, Scala and R. They can also add documentation and explanations.
- **Data Analysts:** Usually prefer SQL Editor because their work mainly involves SQL queries, and the interface is simpler and focused on SQL.

### Visualizations in SQL Editor

We can create visualizations directly from SQL query results.

- Visualization types include Bar, Line, Pie, Area, etc.
- Configure the visualization using:
  - X-axis
  - Y-axis
  - Group By

### Saving and Reusing Queries

- We can save a query along with its visualization in the Workspace.
- Saved queries and their visualizations can be added to Dashboards.
- Dashboards can be shared with other users or published for reporting purposes.

## 8. Creating Dashboards in Databricks

To create a dashboard, go to **Create → Dashboard**.

The dashboard editor has two main sections:

### 1. Data

This section is used to add datasets to the dashboard.

We have two options:

- **Add Data:** Add existing data objects, such as views, created in Databricks.
- **Add SQL Data:** Write a SQL query and use its result as a dataset for the dashboard.

### 2. Visualize

This section is used to design the dashboard and present the data.

We can add different components, such as:

- Textbox – Add titles, descriptions and documentation.
- Table – Display query results in tabular format.
- Select – Add selection controls.
- Filters – Filter dashboard data based on selected conditions.
- Other visual elements to organize and present the data.

## 9. AI/BI Genie

- AI/BI Genie allows users to interact with data using **natural language** instead of writing SQL queries.
- Users can ask business-related questions in plain English and Genie generates answers based on the available data.
- Genie also shows the SQL code it used to generate the answer.
- We can ask Genie to generate visualizations and charts based on the query results.
- Genie Spaces can be shared with other users so they can interact with the data and ask their own questions.