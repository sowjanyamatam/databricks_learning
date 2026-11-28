# Data Engineering Project – Initial Understanding & Planning

Before starting the actual development of a data engineering project, I should first understand the domain, the data, the relationships between datasets, and the project requirements.

The following are the steps I follow before beginning the implementation.

## 1. Understand the Domain Terminologies

Since I am working on an F1 (Formula 1) project, I should first understand the basic terminologies used in this domain.

For example:

- **Circuit:** The racing track or venue where a Grand Prix takes place.
- **Race:** The main Formula 1 event held at a particular circuit.
- **Teams / Constructors:** Organizations that participate in Formula 1 by designing and building cars.
- **Drivers:** Individuals who drive for the teams and compete in races.
- **Results:** Information about how drivers and teams performed in a race.
- **Sprint:** A shorter race held during selected Grand Prix weekends, separate from the main Grand Prix race.

The objective is to understand what each business term means and how it is used in the actual F1 domain.

## 2. Understand Relationships Between Tables

Once I understand the domain, I should explore the datasets and understand how the tables are related to each other.

Things to identify:

- Primary Keys (PK)
- Foreign Keys (FK)
- One-to-one relationships
- One-to-many relationships
- Many-to-many relationships
- How different datasets can be joined together.

For example, understand how drivers, constructors, races, circuits and race results are connected.

This will help me understand the data model and avoid incorrect joins during transformations.

## 3. Understand the Source Data Format

Before designing the ingestion process, I should understand how the source data is provided.

Things to check:

- Is the data provided in CSV, JSON or another format?
- If JSON, is it single-line JSON or multiline JSON?
- Is the JSON nested or does it contain arrays and objects?
- What are the column names and data types?
- Are there any missing, duplicate or inconsistent records?
- Is the data provided as full datasets or incremental files?
- How frequently is new data available?

This will help me decide how to read and ingest the data correctly.

## 4. Understand Technical and Non-Functional Requirements

Before implementation, I should identify the technical requirements and non-functional requirements of the project.

### 4.1 Data Ingestion Requirements

Understand how the source data should be ingested into the platform.

Things to consider:

- Ingest all required datasets with the correct schema (column names and data types).
- Add audit columns such as ingestion timestamp and source file name.
- Store ingested data in Delta format.
- Ensure data integrity and ingestion reliability.
- Decide whether to perform full loads or incremental/delta loads.
- Handle schema changes and unexpected source data.
- Ensure that failed or partially completed ingestion can be recovered.

### 4.2 Data Transformation Requirements

Understand what cleaning and transformation logic needs to be applied.

Things to consider:

- Remove duplicate records.
- Handle null and missing values.
- Remove unnecessary columns.
- Clean and standardize data.
- Follow consistent naming conventions.
- Reshape columns and datasets where required.
- Apply appropriate data types.
- Maintain consistency across related datasets.
- Ensure that primary and foreign key relationships are handled correctly.

### 4.3 Reporting and Analytical Requirements

Understand what business logic needs to be implemented and what insights the final users expect.

Things to consider:

- Identify the required KPIs and metrics.
- Implement business rules and calculations.
- Combine datasets to generate meaningful insights.
- Prepare analytical datasets for reporting.
- Understand what reports and dashboards are expected.

### 4.4 Non-Functional Requirements

Apart from getting the data and business logic correct, I should also consider how the solution will operate in a real production environment.

Things to consider:

- **Scheduling:** Run pipelines at the required time and frequency.
- **Monitoring:** Monitor pipeline execution and data quality.
- **Alerting:** Notify the relevant people when a pipeline fails or an issue occurs.
- **Recovery:** Ensure failed pipelines can be restarted or recovered safely.
- **Data Governance:** Implement appropriate access controls and GDPR compliance where applicable.
- **Data Correction:** Have a process to correct incorrect or historical data.
- **History Analysis:** Maintain historical data to support analysis over time.
- **Rollback:** Have options to restore previous data versions when required.
- **Versioning:** Maintain version history for datasets and pipeline code.
- **Reliability:** Ensure pipelines produce consistent and dependable results.

### Storage Credential: Tells Databricks which AWS IAM role to use for authentication. IAM Permissions Policy: Defines which S3 buckets that IAM role is allowed to access. External Location: Defines the actual S3 path Databricks should access, using that Storage Credential.