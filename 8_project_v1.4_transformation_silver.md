# Silver Layer – Circuits Table Transformation

## Overview

In the Silver layer, we read the data from the Bronze table, clean and transform it, and write the transformed data into a Silver table.

### Reading data from the Bronze table

We can read a Delta Bronze table in two ways:

**Option 1: Using DataFrameReader API**

```python
circuits_df = (
    spark.read
    .format("delta")
    .load("path_to_bronze_table")
)
```

One advantage of using the DataFrameReader API is that we can pass additional options, such as `versionAsOf`, to read a specific historical version of the Delta table.

Example:

```python
circuits_df = (
    spark.read
    .format("delta")
    .option("versionAsOf", 0)
    .load("path_to_bronze_table")
)
```

**Option 2: Using Spark Session – `spark.table()`**

```python
circuits_df = spark.table("catalog.schema.bronze_circuits")
```

This directly reads the table using its Unity Catalog table name.

---

## Transformations in the Silver Layer

### 1. Remove unnecessary columns

Select only the columns required for analytics and remove unnecessary columns.

We can use `.select()` or `.drop()`.

Using `.select()`:

```python
circuits_df.select("circuit_id", "circuit_name", "location")
```

The `.select()` method accepts:
- Column names as strings.
- Column expressions using `functions.col()`.

Example:

```python
circuits_df.select(
    functions.col("circuit_id"),
    functions.col("circuit_name")
)
```

### 2. Rename columns using snake_case

Rename columns to snake_case to make them easier to read and maintain meaningful column names.

We can use:

**For renaming one column – `withColumnRenamed()`**

```python
circuits_df.withColumnRenamed("circuitName", "circuit_name")
```

**For renaming multiple columns – `withColumnsRenamed()`**

We can pass a dictionary containing the old and new column names.

```python
circuits_df.withColumnsRenamed({
    "circuitName": "circuit_name",
    "countryName": "country_name"
})
```

### 3. Remove duplicates and NULL values

**A. Removing NULL values**

We can use `.filter()` to filter out rows containing NULL values.

The filter condition can be provided as:
- A SQL-style condition string.
- A column expression.

Example:

```python
circuits_df.filter("circuit_id IS NOT NULL")
```

Or:

```python
circuits_df.filter(
    functions.col("circuit_id").isNotNull()
)
```

`.where()` is an alias for `.filter()`, so both can be used interchangeably.

**B. Removing duplicate records**

We can use `.distinct()` to remove duplicate rows by considering all columns.

```python
circuits_df.distinct()
```

If we want to check duplicates based on specific columns, we can use `.dropDuplicates()` and pass the column names.

```python
circuits_df.dropDuplicates(["circuit_id"])
```

This keeps one row for each distinct `circuit_id` value.

### 4. Convert column values to Title Case

Some string column values may need to be converted to Title Case for consistent formatting.

We can use `functions.initcap()`.

Example:

```python
circuits_final_df = (
    circuits_distinct_df
    .withColumn(
        "circuit_name",
        functions.initcap(functions.col("circuit_name"))
    )
    .withColumn(
        "locality",
        functions.initcap(functions.col("locality"))
    )
)
```

`initcap()` converts the first letter of each word to uppercase and the remaining letters to lowercase.

### 5. Write the transformed DataFrame to the Silver table

Once all the required transformations are completed, we write the final DataFrame to the Silver Delta table using the `.write` method.

The write operation saves the transformed data into the Silver layer.

---

## Practical Implementation

All the above transformations and examples were implemented in my notebook:

`/formula1_project/03_silver/1_tranform_circuits.ipynb`

Refer to this notebook for the actual implementation and code examples.


Performed the required transformations on other Bronze DataFrames according to the schema and requirements of each table.

Tables covered:

- **Races**
- **Constructors**
- **Drivers**
- **Results**
- **Sprints**

For each table, applied the necessary naming, formatting and data-cleaning transformations before loading the data into Silver.

### Special transformation – Drivers table

In the Drivers table, the driver's name was available as a nested JSON structure with two fields:

- `givenName`
- `familyName`

Combined these two fields into a single `driver_name` column using `concat_ws()` and applied `initcap()` to format the name.

Also dropped the original nested `name` column after extracting the required values.

```python
drivers_concatenate_df = (
    drivers_naming_df
    .withColumn(
        "driver_name",
        functions.initcap(
            functions.concat_ws(
                " ",
                functions.col("name.givenName"),
                functions.col("name.familyName")
            )
        )
    )
    .drop("name")
)
```

## 2. Different Approaches to Writing Transformations

While transforming the Results table, I tried different approaches to understand how to structure PySpark transformations.

### Approach 1 – Fully chained transformations

Instead of performing each transformation separately and checking the intermediate DataFrame, chained all transformations together in a single expression.

**Advantages:**
- Less repetitive code.
- Keeps related transformations together.

**Disadvantages:**
- Can become difficult to read when many transformations are chained.
- Debugging becomes harder because there are no clearly named intermediate DataFrames to inspect.
- If an error occurs, identifying which transformation caused it can be more difficult.

### Approach 2 – Grouping transformations into separate stages

For learning purposes, grouped some transformations into one cell and performed the remaining transformations in subsequent cells.

This allowed me to inspect intermediate DataFrames and verify the output at different stages.

**Advantages:**
- Easier to understand the transformation flow.
- Intermediate results can be inspected.
- Easier to identify and debug errors.

**Disadvantages:**
- Can introduce more intermediate DataFrame variables.
- Too many separate stages can make the notebook unnecessarily long.

## 3. Final Understanding – Balanced Approach

A balanced approach is better when building production data pipelines.

Rather than chaining every transformation into one large expression or splitting every single transformation into a separate step:

- Group logically related transformations together.
- Use meaningful DataFrame variable names.
- Keep complex transformations separate when they need additional validation or debugging.
- Write the final DataFrame to the Silver Delta table after validating the transformations.

**Performance understanding:**

Breaking transformations into multiple DataFrame variables does not automatically introduce performance overhead.

PySpark uses lazy evaluation. Simply creating intermediate DataFrame variables does not mean Spark executes each transformation separately.

Actions such as `display()` and `count()` trigger execution, so repeatedly inspecting intermediate DataFrames can result in additional Spark jobs.

### Focus on readable, maintainable and logically grouped transformations rather than trying to write everything in one chained expression.