# Data Ingestion – Landing to Bronze

## 1. Overview of Data Ingestion in Spark

Spark provides three main APIs for working with data:

1. **DataFrameReader API** – Used to read/load data from source files.
2. **DataFrame API** – Used to transform data. It provides functions for working with datatypes, rows, columns, window functions, grouping, etc.
3. **DataFrameWriter API** – Used to write/save the processed data to a destination.

### Our ingestion approach

The objective is to load data from the Landing Volume files into the Bronze schema as Delta tables.

During ingestion, we can:
- Define or infer the schema (column names and datatypes).
- Add additional metadata columns, such as ingestion timestamp and source file path.
- Handle bad records.
- Store the ingested data in Delta format.

**Why Delta format?**

Delta Lake provides ACID transactions and reliability guarantees, including consistent reads and writes. A normal CSV file does not provide these transactional guarantees.

## 2. Reading Files – DataFrameReader API

We can use the `spark` variable to read data.

`spark` is the entry point to Spark, representing the SparkSession. Databricks automatically creates this SparkSession for us in notebooks.

We can refer to the following documentation for available methods:

- PySpark → SQL → Spark → Input/Output
- PySpark → DataFrame documentation

### Different ways to read files

We can use:
- `.csv()` – To read CSV files.
- `.json()` – To read JSON files.
- `.format()` and `.load()` – A more generic approach to read different file formats.

We can also use `.option()` to pass additional configurations, such as whether the file contains a header.

Example:

```python
circuits_df = (
    spark.read
    .format('csv')
    .option('header', 'true')
    .load('/Volumes/formula1_main_catalog/landing/files/circuits.csv')
)

display(circuits_df)
```

`display(df)` is used in Databricks to display the DataFrame output.

## 3. Schema Inference vs Explicit Schema Definition

When reading files, we need to define the datatypes of the columns.

There are two approaches:

### A. Schema Inference

We can use:

```python
.option('inferSchema', True)
```

Spark analyses the data and tries to automatically identify the appropriate datatypes for each column.

**Why is this not ideal for production?**

- It is not predictable. If the source data changes, the inferred schema might also change.
- Schema inference requires Spark to examine the data to determine the datatypes, which can introduce additional processing overhead (for CSV, this can involve an extra pass over the data).

### B. Explicit Schema Definition

Instead of allowing Spark to infer the schema, we can define it ourselves using:

- `StructType` – Defines the complete schema.
- `StructField` – Defines an individual column, its datatype and whether it can contain NULL values.

This gives us better control and predictability over the schema.

Both approaches are used in the industry, but explicitly defining the schema is generally preferred for production ingestion pipelines.

Example:

```python
from pyspark.sql.types import StructType, StructField, IntegerType, StringType

circuits_schema = StructType([
    StructField('circuitId', IntegerType(), True),
    StructField('circuitRef', StringType(), True),
    StructField('name', StringType(), True),
    StructField('location', StringType(), True),
    StructField('country', StringType(), True)
])
```

We can then use this schema while reading the file:

```python
circuits_df = (
    spark.read
    .format('csv')
    .option('header', 'true')
    # .option('inferSchema', 'true')
    .schema(circuits_schema)
    .load('/Volumes/formula1_main_catalog/landing/files/circuits.csv')
)
```

- we can define schema using DDL method as well. (Refer pyspark Documentation)

## 4. Handling Bad Records

Sometimes the source data might not match the schema we defined.

For example, we expect a column to contain String values, but the source file contains an incompatible value.

Spark provides three modes to handle such records:

1. **PERMISSIVE (Default mode)**
   - Continues processing even when some records do not match the schema.
   - Incompatible values are generally replaced with NULL, and malformed records can be captured in a corrupt-record column if configured.
   - This is useful in the Bronze layer because we generally prefer to ingest as much source data as possible rather than fail the entire ingestion.

2. **DROPMALFORMED**
   - Drops malformed records.
   - Continues processing the remaining valid records.

3. **FAILFAST**
   - Fails the job immediately when it encounters a malformed record.

### Practical example

I tested this by changing the `country` column datatype in my schema from `StringType()` to `DoubleType()`.

The actual source file contains country names, which are strings.

**When I used FAILFAST:**

```python
.option('mode', 'FAILFAST')
```

Spark threw an error because the country values could not be converted into double values.

**When I used PERMISSIVE:**

```python
.option('mode', 'PERMISSIVE')
```

The ingestion completed successfully, but the incompatible country values were populated as NULL.

This helped me understand how Spark handles schema mismatches depending on the selected mode.

## 5. Adding Metadata Columns

Spark DataFrames are immutable. This means we cannot directly modify an existing DataFrame.

Whenever we perform a transformation, Spark returns a new DataFrame. Therefore, we assign the result to a new DataFrame variable.

We can use `withColumn()` to add new columns.

For our ingestion process, we want to capture:

- `ingestion_timestamp` – When the data was ingested.
- `source_file` – The original source file path.

### Adding ingestion timestamp

```python
from pyspark.sql import functions

circuits_final_df = (
    circuits_df
    .withColumn('ingestion_timestamp', functions.current_timestamp())
)
```

`current_timestamp()` returns the current timestamp when the query is evaluated.

### Adding source file path

```python
from pyspark.sql import functions

circuits_final_df = (
    circuits_df
    .withColumn('ingestion_timestamp', functions.current_timestamp())
    .withColumn('source_file', functions.col('_metadata.file_path'))
)
```

**Understanding `_metadata.file_path`:**

Databricks provides the `_metadata` column with file-level metadata when reading supported files.

`_metadata.file_path` gives us the path of the source file from which the record was read.

This is useful for tracking the origin of records and debugging ingestion issues.

## 6. Writing Data to the Bronze Layer – DataFrameWriter API

Once we have read the source data, applied the schema, handled bad records and added metadata columns, we can write the DataFrame to the Bronze layer.

We use the DataFrameWriter API.

```python
(
    circuits_final_df
    .write
    .format('delta')
    .mode('overwrite')
    .saveAsTable('formula1_main_catalog.bronze.circuits')
)
```

### Understanding the methods

- `.write` – Accesses the DataFrameWriter API.
- `.format('delta')` – Specifies that we want to save the data in Delta format.
- `.mode('overwrite')` – Specifies the write mode.
- `.saveAsTable()` – Saves the DataFrame as a table in Unity Catalog.

### Different write modes

We mainly use:

- `overwrite` – Replaces the existing table data.
- `append` – Adds new records to the existing table.

Here, I am using `overwrite` for the initial ingestion.

The fully qualified table name follows this structure:

`catalog.schema.table`

In our case:

`formula1_main_catalog.bronze.circuits`

## 7. Reading the Bronze Table

After writing the data, we can verify it by reading the Bronze table.

There are two ways to read it.

### A. Using SQL

```sql
%sql

SELECT *
FROM formula1_main_catalog.bronze.circuits;
```

### B. Using PySpark

```python
display(spark.table('formula1_main_catalog.bronze.circuits'))
```

**Important:**

`spark.table()` reads an existing table and returns its data as a Spark DataFrame.

We can then use the normal DataFrame API to perform further transformations.

---

## 8. Ingestion Flow – Summary

Our current ingestion process looks like this:

1. Read the source CSV file from the Landing Volume using the DataFrameReader API.
2. Define the schema explicitly using `StructType` and `StructField`.
3. Configure how Spark should handle bad records.
4. Add metadata columns using `withColumn()`.
   - Ingestion timestamp
   - Source file path
5. Write the DataFrame to the Bronze schema in Delta format using the DataFrameWriter API.
6. Verify the Bronze table using SQL or PySpark.

**Overall flow:**

`Landing Volume (CSV/JSON) → DataFrameReader → Schema & Bad Record Handling → Add Metadata → DataFrameWriter → Bronze Delta Table`

## 9. Configuration Notebook – Avoid Hardcoding Values

Instead of hardcoding Unity Catalog object names, source file paths and target table names in every ingestion notebook, we can maintain them in a separate **Configuration Notebook**.

This makes our notebooks reusable and easier to maintain.

### What can we store in the Configuration Notebook?

For example:
- Catalog name
- Schema names (Landing, Bronze, Silver, Gold)
- Landing Volume path
- Source file names
- Target table names

### Example: Configuration Notebook

Create a separate notebook called `configuration`.

```python
catalog = 'formula1_main_catalog'

landing_schema = 'landing'
bronze_schema = 'bronze'
silver_schema = 'silver'
gold_schema = 'gold'

landing_folder_path = '/Volumes/formula1_main_catalog/landing/files'
```

### Using the Configuration Notebook in Ingestion

We can use the `%run` magic command in our ingestion notebook to execute another notebook and access its variables.

```python
%run ../00_common_config/1_env_config

source_file = f"{landing_folder_path}/races.csv"
table_name = f"{catalog_name}.{bronze_schema}.races"
```

Once executed, the variables defined in the configuration notebook become available in the current ingestion notebook.

We can now use these variables instead of hardcoding values.

### Why use a Configuration Notebook?

- Avoids repeating hardcoded catalog, schema and file path values.
- Makes notebooks easier to maintain.
- If a catalog or schema name changes, we can update it in one place.
- Makes ingestion notebooks more reusable across different datasets.

**My understanding:** The configuration notebook acts as a central place to maintain project-level configuration values, while individual ingestion notebooks use those values to read source files and write target tables.

## 10. Refactoring Code – Creating Reusable Helper Functions

As we start ingesting multiple datasets, we may notice that some pieces of code are repeated across ingestion notebooks.

For example, adding ingestion timestamps and source file paths is something we need to do for multiple datasets.

Instead of repeating the same code in every ingestion notebook, we can create reusable helper functions in a separate notebook.

### Creating a Helper Function

I created a separate notebook to store common helper functions.

For example, the following function adds ingestion metadata columns to a DataFrame:

```python
# Helper function

from pyspark.sql import functions

def add_ingestion_metadata(df):
    return (
        df.withColumn('race_timestamp', functions.current_timestamp())
          .withColumn('races_source_file', functions.col('_metadata.file_path'))
    )
```


The function is reusable, so we can pass different DataFrames to it.

### Using the Helper Function in Ingestion Notebooks

We can now call the function whenever required:

```python
circuits_final_df = add_ingestion_metadata(circuits_df)
```

Similarly, we can use it for other datasets:

```python
races_final_df = add_ingestion_metadata(races_df)
```

### Why Refactor Code?

- Avoids repeating the same code across multiple notebooks.
- Makes the ingestion notebooks cleaner and easier to understand.
- If we need to change the metadata logic, we only need to update the helper function in one place.
- Makes the code reusable across multiple datasets.

**My understanding:** Configuration notebooks store commonly used configuration values, whereas helper notebooks store reusable functions. Both help avoid duplication and make our project easier to maintain.

## 11. Ingesting JSON Files – Handling Nested JSON

Ingesting JSON files is similar to CSV ingestion. Most of the process remains the same.

The main difference is that we use `.format('json')` instead of `.format('csv')`.


### Defining Schema for Nested JSON

JSON files can contain nested structures (objects inside objects).

For example, the drivers JSON contains a `name` object with two fields:
- `givenName`
- `familyName`

When defining a schema for nested JSON, we first define the inner schema and then use it while defining the outer schema.

We use `StructType` and `StructField` to define these structures.

**Step 1: Define the inner schema (name object)**

```python
from pyspark.sql.types import *

# Nested schema - name object

name_schema = StructType([
    StructField('givenName', StringType()),
    StructField('familyName', StringType())
])
```

Here, `name_schema` represents the structure of the nested `name` object.

**Step 2: Define the outer schema (drivers)**

```python
# Outer schema

drivers_schema = StructType([
    StructField('driverId', StringType()),
    StructField('name', name_schema),
    StructField('dateOfBirth', DateType()),
    StructField('nationality', StringType()),
    StructField('url', StringType())
])
```

Here, the `name` field uses the previously defined `name_schema`.

This allows us to represent nested JSON structures in our Spark DataFrame schema.

### Important – Bronze Layer

In the Bronze layer, our intention is to ingest the source data as it is, without changing its original structure.

For nested JSON, we preserve the nested structure rather than flattening it into separate columns.

We can perform flattening and other structural transformations in the Silver layer when required.

## 12. Reading Multiple JSON Files – Single-line vs Multiline JSON

When ingesting JSON data, we need to understand whether the JSON files are single-line or multiline.

### 1. Single-line JSON in Multiple Files

If we have multiple JSON files in the same folder, we can provide the folder path instead of an individual file path.

Spark automatically reads all the supported files in that folder.

Example:

```python

source_file = f"{landing_folder_path}/sprints"

drivers_df = (
    spark.read
    .format('json')
    .schema(drivers_schema)
    .load(source_file)
)
```

We don't need to read each JSON file separately. Spark takes care of reading the files from the specified folder.

### 2. Multiline JSON

Sometimes JSON data is spread across multiple lines instead of having one complete JSON record per line.

In this case, we need to specify:

```python
.option('multiline', 'true')
```

Example:

```python
drivers_df = (
    spark.read
    .format('json')
    .option('multiline', True)
    .schema(drivers_schema)
    .load('/Volumes/formula1_main_catalog/landing/files/drivers.json')
)
```

