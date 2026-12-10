# Incremental Loading – F1 Project (Implementation)

##  Passing Batch ID Between Notebooks

- In the Bronze layer, every table should have a `batch_id` column.
- This helps us identify which records belong to which batch.
- We can filter data using `batch_id` and process only the required batch.

### Passing Parameters Between Notebooks and Tasks

There are two ways to pass parameters:

**A. Using dbutils Widgets**

We can create and access notebook parameters using widgets.

```python
# Create a text widget
dbutils.widgets.text("batch_id", "")

# Get the widget value
batch_id = dbutils.widgets.get("batch_id")
```

**B. Using Task Values**

- Databricks Jobs also supports task values.
- We can set a value in one task and retrieve it in another task.
- Useful when one task generates a value that needs to be passed to downstream tasks.

---

## 1. Bronze Layer – Incremental Loading

In Bronze, our objective is to preserve the incoming source data and maintain batch-level traceability.

We use two approaches:

### A. New Batch – Append

- If a new batch arrives, append the data to the existing Bronze table.
- Add the corresponding `batch_id` to every record.
- This ensures that previous batches remain available.

### B. Same Batch – Delete and Reload (Overwrite)

- If we rerun an already processed batch, we should replace only that particular batch's data.
- We can achieve this using `partitionBy()` and `replaceWhere`.

Example:

```python
(
    bronze_df
    .write
    .format("delta")
    .mode("overwrite")
    .partitionBy("batch_id")
    .option("replaceWhere", f"batch_id = '{batch_id}'")
    .saveAsTable(bronze_table)
)
```

### Understanding partitionBy() vs replaceWhere

These two functions serve different purposes.

**1. partitionBy()**

- Controls how data is physically organised in storage.
- Creates separate folders based on the partition column.
- For example, partitioning by `batch_id` creates separate folders for each batch.
- It helps with query performance because Databricks can skip irrelevant partitions when filtering.

**2. replaceWhere**

- Controls which existing data should be replaced during an overwrite operation.
- For example, `batch_id = '2025-01'` means replace only the records belonging to that batch.
- Other batch data remains untouched.

**Important difference:**

| partitionBy() | replaceWhere |
|---|---|
| Controls physical data organisation | Controls which data gets overwritten |
| Creates partition-based folder structure | Selectively replaces matching data |
| Does not automatically overwrite an existing partition | Replaces only the specified matching data |
| Can improve query performance | Helps safely reload a particular batch |

**Remember:**
- `partitionBy()` alone does not mean that only the matching batch will be overwritten.
- `replaceWhere` is what restricts the overwrite to the specified condition.
- `replaceWhere` is not the same as MERGE.

### How Does This Look in S3 and Databricks?

When we partition Bronze data using `batch_id`, the S3 folder structure will look something like:

```text
bronze/
    circuits/
        batch_id=2025-01/
        batch_id=2025-02/
    races/
        batch_id=2025-01/
        batch_id=2025-02/
```

- The actual data files inside these folders are Parquet files.
- Delta Lake maintains its transaction log separately in the `_delta_log` folder.
- In Databricks Catalog, we can identify partitioned tables through the partition information (partition key).

---

## 2. Silver Layer – Incremental Loading Using MERGE

In Silver, we use Delta Lake's MERGE functionality to perform incremental updates.

### Steps involved:

1. Receive the `batch_id` parameter.
2. Read only the Bronze records belonging to that batch.
3. Perform the required transformations.
4. Add audit columns:
   - `created_timestamp`
   - `updated_timestamp`
   - `batch_id`
5. Perform MERGE into the existing Silver table.

### Understanding MERGE

MERGE handles two scenarios:

**A. When the record already exists (MATCHED)**

- Update the existing record with the incoming data.
- Update `updated_timestamp`.
- Do not update `created_timestamp`, because it represents when the record was originally created.

**B. When the record does not exist (NOT MATCHED)**

- Insert a new record.
- Set both `created_timestamp` and `updated_timestamp`.

### Important: Handling Older Batch Reruns

We need to make sure that rerunning an older batch does not overwrite newer data in Silver.

For example:

- Batch 2025-01 has already been processed.
- Batch 2025-02 has subsequently updated a particular record.
- If we rerun 2025-01, the older data should not overwrite the newer version.

To handle this, our MERGE logic should include an appropriate batch/version comparison condition.

For example, update only when the incoming batch id is newer than the existing batch id

**Important:** MERGE does not automatically prevent older data from overwriting newer data. We need to implement this condition explicitly.

### Important Points About MERGE

- MERGE works on an already existing Delta table.
- If the target table does not exist, we must create it first.

---

## 3. Gold Layer – Incremental Loading

- Receive the `batch_id` parameter.
- Read the relevant records from Silver using the batch ID.
- Perform the required aggregations and business transformations.
- Write the results into Gold.

Since Silver already handles the incremental updates and protects against older batch data overwriting newer records, Gold can process the relevant changes rather than reprocessing the complete dataset.

For safe Gold reruns, we should also use appropriate MERGE/upsert logic for the affected business keys instead of blindly appending duplicate results.

---

## 4. Lakeflow Jobs – Automating Incremental Loading

I have implemented the incremental loading process using Lakeflow Jobs.

The overall workflow consists of the following steps:

### A. Identify the Batch

Created a notebook to identify which batch needs to be processed.

- Check the landing folder to get the available batch folders.
- Read the already processed batches from the `batch_control_table`.
- Compare both and identify the batches that have not been processed yet.

### B. Create the Batch

Once a new batch is identified:

- Insert a new record into the `batch_control_table`.
- Store the following details:
  - `batch_id`
  - `status`
  - `created_timestamp`
  - `updated_timestamp`
- Set the initial status to `IN_PROGRESS`.

### C. Execute the Incremental Loading Sub-Job

- Created a separate sub-job containing the Bronze, Silver and Gold notebooks.
- Pass the identified `batch_id` as a parameter to this sub-job.
- The batch ID is passed down to the individual notebooks.
- Each notebook processes only the data belonging to that batch.

### D. Mark the Batch as Complete

- After the incremental loading sub-job finishes successfully, execute the final notebook.
- Update the corresponding record in `batch_control_table`.
- Change its status to `COMPLETED`.
- Update the `updated_timestamp`.

### Overall Job Flow

```text
Identify Batch
      |
      v
Create Batch
(Insert into batch_control_table)
      |
      v
Run Incremental Loading Sub-Job
      |
      +---- Bronze
      |
      +---- Silver
      |
      +---- Gold
      |
      v
Mark Batch as Complete
(Update batch_control_table)
```

### Job Parameters

We can provide parameters at two levels:

- **Job Level:** Define parameters at the job level. These are passed down to the tasks.
- **Task Level:** Define parameters specifically for an individual task.

Job-level parameters are pushed down to tasks by default. Task-level parameters can override the corresponding job-level values.

---

## 15. Batch Control Table – Overall Purpose

The `batch_control_table` helps us maintain the processing status of different batches.

Example:

| batch_id | status |
|---|---|
| 2025-01 | COMPLETED |
| 2025-02 | COMPLETED |
| 2025-03 | IN_PROGRESS |
| 2025-04 | Not yet processed |

It helps us:

- Identify new batches.
- Avoid unnecessarily processing completed batches.
- Track batches currently being processed.
- Maintain batch-level processing history.
- Monitor the overall incremental loading process.

**Key takeaway:** The batch control table acts as the tracking mechanism for our incremental pipeline, while the batch ID controls which data gets processed in Bronze, Silver and Gold.

