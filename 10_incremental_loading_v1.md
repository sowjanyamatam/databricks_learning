# Incremental Loading – F1 Project

## 1. Full Load vs Incremental Load

- Until now, I have been using **Full Load** in my project.
- Every time the pipeline runs, the existing data in Bronze, Silver and Gold gets overwritten with the complete dataset.
- In modern data engineering, full loading is not always efficient. Even if only a small amount of data changes, we don't want to reload everything.
- Instead, we use **Incremental Loading**, where we process only new or changed data.

## 2. Different Approaches to Incremental Loading

There are different ways to implement incremental loading:

- **Auto Loader:** Advanced functionality for incremental file ingestion.
- **Spark Declarative Pipelines:** Can be used to build incremental data pipelines.
- **Streaming:** Process data continuously as it arrives.
- **Batch-based Incremental Loading:** Process data in batches (daily, weekly, etc.).

In my F1 project, I am implementing a simple **batch-based incremental loading approach**.

## 3. Batch Control Table

I use a `batch_control` table to track the batches and their processing status.

Basic workflow:

1. Identify the next batch by checking the list of `batch_id` values in the control table.
2. Create a new batch if it has not already been processed.
3. Process the data belonging to that batch.
4. Update the batch status to **Complete** in the control table.

This helps track which batches have been processed and which are still pending.

## 4. Types of Data in Batch Loading

Batch data can arrive at different intervals, such as daily, weekly, etc.

There are two important types of data:

### A. Snapshot Data

- Contains the complete current dataset, including historical records, new records and changed records.
- We can replace the existing data in the Lakehouse with the latest snapshot.
- These are mostly dimension tables that change slowly over time (Slowly Changing Dimensions).

**In my F1 project:**
- Circuits
- Races
- Drivers
- Constructors

### B. Change Data

- Contains only new and changed records rather than the complete dataset.
- We need to apply appropriate logic to identify and update existing records or insert new ones.
- These are mostly fact tables containing measures and transactional data.

**In my F1 project:**
- Results
- Sprints

## 5. Incremental Loading Strategy – Medallion Architecture

### Bronze Layer

- Append incoming data, whether it is snapshot data or change data.
- Keep the data as close to the source as possible.
- This helps with debugging and historical tracking.
- Add a `batch_id` column to identify which batch each record belongs to.

### Silver and Gold Layers

Apply different loading strategies depending on the type of data:

| Data Type | Loading Strategy |
|---|---|
| Snapshot data | Overwrite |
| Change data | MERGE (upsert) |

- **Overwrite:** Replace the existing dataset with the latest snapshot.
- **MERGE:** Insert new records and update existing records based on the matching key.

**Key takeaway:** Bronze preserves incoming batch data for traceability, while Silver and Gold apply the appropriate transformations and loading strategies to maintain the latest analytical data.

## 6. Limitations of Overwrite Strategy

- Overwriting snapshot data in Silver and Gold can create problems when we need to rerun an older batch.
- For example, if we process a newer batch and then rerun an older batch, the Silver and Gold tables might end up containing an older snapshot.
- This means our final data may no longer represent the latest state.

### Better Approach – MERGE

- To handle this more robustly, we can implement **MERGE logic for both snapshot and change data**.
- Instead of blindly overwriting the existing data, we compare incoming records with existing records using appropriate keys.
- New records are inserted, and existing records are updated when required.
- This helps us handle batch reruns without accidentally replacing newer data with older data.

## 7. Updating Existing Notebooks

- We already have notebooks created for the Full Load pipeline.
- To support incremental loading, we may need to modify these notebooks.
- One important change is to introduce `batch_id` as a parameter.
- This allows the notebook to process data belonging to a particular batch instead of processing the entire landing folder.

## 8. Setting Up the Incremental Loading S3 Structure

For incremental loading, we need to organise the landing folders based on batches.

### S3 Bucket Setup

Created a separate S3 bucket: `s3://db-aws-formula1-project-incremental`

Created the following folders:

- landing, bronze, silver, gold

### Landing Folder Structure

Inside the landing folder, created a batch folder:

`landing/2025-01/`

Uploaded the following files into this batch:

- circuits, races, drivers, constructors, results, sprints

### Understanding the First Batch

- The first batch (`2025-01`) acts as the **initial load / cutover batch**.
- It contains the historical F1 data from 1950 up to the first race of 2025.
- Subsequent batches will contain data for specific new races.
- This allows us to process only the new data arriving in each batch rather than reprocessing the entire historical dataset.

## 9. Databricks Setup for Incremental Project

After creating the new S3 bucket:

1. Created a new external location pointing to the incremental S3 bucket.
2. Updated the AWS IAM role policy with the required permissions for the new bucket.
3. Created a separate Unity Catalog catalog.
4. Created the required schemas: landing, bronze, silver and gold.
5. Created a volume inside the landing schema to access the incoming files.