## Unity Catalog

Earlier, when data stored in external storage such as **Amazon S3, Google Cloud Storage (GCS), or Azure Storage** needed to be accessed from Apache Spark, Databricks commonly used **DBFS** and the **Hive Metastore**.

These older approaches had limitations around **centralized security, access control, governance, and data management**, especially as organizations grew.

**Unity Catalog** was introduced to provide a centralized governance layer for data and AI assets across Databricks.

It helps organizations:

* Organize data and other data assets.
* Control **who can access what data**.
* Enforce security and access policies.
* Apply governance consistently.
* Track and manage data across different workspaces.

## Unity Catalog Object Hierarchy

The main hierarchy in Unity Catalog is:

```text
Metastore
    ↓
Catalog
    ↓
Schema (Database)
    ↓
Tables / Views / Functions / Volumes
```

### Metastore

The **Metastore** is the top-level container in Unity Catalog.

It contains the metadata and governance information for the objects managed by Unity Catalog.

### Catalog

A **Catalog** is the next level below the Metastore and is used to organize data at a high level.


### Schema

A **Schema** (also called a database) is contained within a Catalog and provides another level of organization.


### Tables

Tables contain structured data.

Unity Catalog supports:

* **Managed tables** – Databricks manages both the table's data and metadata.
* **External tables** – the data is stored in an external storage location, while Unity Catalog manages the metadata and access.

Managed tables in Databricks use **Delta Lake by default**.

External tables can point to data stored in formats such as **Parquet, CSV, or JSON**, depending on the use case.

### Views

A **View** is a logical representation of data created using a SQL query. It does not necessarily store a separate copy of the underlying data.

### Functions

Functions are reusable pieces of logic that can be used in SQL or other supported workloads.

### Volumes

**Volumes** provide governed access to files stored in cloud object storage through Unity Catalog.

They are particularly useful for working with **semi-structured or unstructured files**, such as: CSV files, JSON files, Images, PDFs, Text files

Volumes can be:

* **Managed volumes** – storage is managed by Databricks.
* **External volumes** – files are stored in an external storage location managed outside Databricks.

## Other Unity Catalog Objects

Unity Catalog also contains objects used for **data sharing, external storage, authentication, and connectivity**, such as:

* **Storage Credentials**
* **External Locations**
* **Connections**
* **Service Credentials**
* **Shares**
* **Recipients**
* **Providers**


![object_model](images/object_model_uc.png)


These objects help Unity Catalog securely connect to external systems and manage access to data across different environments.
