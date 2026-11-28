# Formula1 Data Engineering Project – Setup

## 1. AWS S3 Bucket Setup

- Created an AWS S3 bucket named **`db-aws-formula1-project`**.
- Created four folders inside the bucket:
  - `landing/`
  - `bronze/`
  - `silver/`
  - `gold/`
- Uploaded sample CSV and JSON files into the `landing/` folder.

**S3 folder structure:**

```text
db-aws-formula1-project/
│
├── landing/
│   ├── CSV files
│   └── JSON files
│
├── bronze/
├── silver/
└── gold/
```

## 2. Databricks Storage Credential and External Location

- Used the existing storage credential **`databricks-aws-sc-2026`**.
- Created an external location named **`db_aws_formula1_project_ext_loc`**.
- Configured the external location with the following S3 path:

  `s3://db-aws-formula1-project/`

- Updated the AWS IAM access policy to include the project S3 bucket in the permission list. This resolved the access/permission error encountered while configuring the external location.

**Understanding:**

- Storage credential provides the authentication mechanism to access AWS S3.
- External location connects the S3 path with the storage credential.
- Unity Catalog uses the external location to govern access to the registered cloud storage path.

## 3. Unity Catalog – Catalog and Schemas

- Created a catalog named **`formula1_main_catalog`**.
- Created four schemas inside the catalog:
  - `landing`
  - `bronze`
  - `silver`
  - `gold`

**Catalog structure:**

```text
Metastore
   │
   └── formula1_main_catalog
          │
          ├── landing
          ├── bronze
          ├── silver
          └── gold
```

- For the Bronze, Silver and Gold schemas, configured S3 paths using the `MANAGED LOCATION` option in the SQL syntax.
- These locations use paths within the project S3 bucket.
- Created a Volume inside the Landing schema to access the raw files stored in S3.

**Important:** A managed location defines the storage root that Unity Catalog uses for managed tables and volumes. Managed storage does not necessarily mean Databricks owns the physical storage. The underlying S3 bucket can belong to my AWS account.

## 4. Volume Creation – Landing Schema

- Created a Volume named **`files`** inside the `landing` schema.

Full volume name:

`formula1_main_catalog.landing.files`

Volume path:

```text
/Volumes/formula1_main_catalog/landing/files
```

- The Volume provides a Unity Catalog-governed way to access non-tabular files stored in cloud storage, such as CSV and JSON files.
- The Volume points to the existing S3 storage location; it does not create another copy of the files.

Successfully accessed the files using:

```sql
%fs ls /Volumes/formula1_main_catalog/landing/files
```

## 5. Accessing Files Through External Location vs. Volume

Tested accessing the same S3 files using two different approaches.

**Method 1 – Direct access through S3 path:**

```sql
%fs ls s3://db-aws-formula1-project/landing
```

This accesses the S3 path directly using the permissions granted through the external location.

**Method 2 – Access through Unity Catalog Volume:**

```sql
%fs ls /Volumes/formula1_main_catalog/landing/files
```

This accesses the files through the Volume created inside Unity Catalog.

### Difference Between External Location and Volume

**External Location:**

- Registers a cloud storage path in Unity Catalog.
- Associates the storage path with a storage credential.
- Provides governed access to the registered S3 location.
- Uses permissions such as `READ FILES` and `WRITE FILES`.

**Volume:**

- A Unity Catalog object created inside a schema.
- Provides a governed way to access non-tabular files stored in cloud storage.
- Allows permissions to be granted separately at the Volume level.
- Uses permissions such as `READ VOLUME` and `WRITE VOLUME`.

**Key Difference:**

- External Location → Registers the S3 path and provides the foundation for accessing it.
- Volume → Provides a governed interface for accessing files through Unity Catalog.

A Volume is not always required to access files through an external location. However, Databricks generally recommends using Unity Catalog Volumes for governed access to non-tabular files.