# Introduction to Delta Lake

## 1. What is Delta Lake?

- Delta Lake is a storage layer built on top of Parquet files.
- It adds a transaction log (`_delta_log`) on top of Parquet to provide:
  - ACID transactions
  - Reliable and consistent reads and writes
  - Version history
  - Time travel
  - Support for data modifications (INSERT, UPDATE, DELETE, MERGE)

**In a nutshell:** Delta Lake = Parquet files + Transaction Log.

## 2. What happens when a Delta table is created?

When a Delta table is created in Databricks, two things happen:

1. Table metadata is registered in Unity Catalog.
2. The physical table structure and Delta transaction log are created in cloud storage.

For example, when creating an empty Delta table:

- A folder is created in cloud storage.
- A `_delta_log` folder is created inside it.
- Even if no data is inserted, an initial JSON transaction log file (`00000000000000000000.json`) is created.
- Since the table is empty, there are no Parquet data files yet.

**Important:** The initial JSON file records the table creation transaction and its metadata.

## 3. What happens when data is inserted?

When new data is inserted into a Delta table:

1. Data is written into Parquet files.
2. A new JSON transaction log file is created inside `_delta_log`.
3. The transaction log records the changes made to the table, including which Parquet files were added or removed.

For example:

- Table creation → Version 0 → Initial JSON log.
- First INSERT → Version 1 → New JSON log + Parquet data file.
- Second INSERT → Version 2 → New JSON log + another Parquet data file.

**Note:** A new transaction log entry is created for each committed transaction, not for every individual row inserted. Similarly, a transaction may create multiple Parquet files or none, depending on the operation.

## 4. How does Delta Lake support ACID?

Delta Lake uses its transaction log (`_delta_log`) to manage changes to the table.

The transaction log helps ensure:

- **Atomicity:** A transaction either commits completely or does not become visible.
- **Consistency:** Transactions preserve the table's defined rules and constraints.
- **Isolation:** Concurrent operations are coordinated to prevent inconsistent reads and writes.
- **Durability:** Once a transaction is committed, its changes are recorded and can be recovered.

The transaction log is central to maintaining a consistent view of the table.

## 5. Where can I find the Delta table storage location?

To find the physical storage location of a Delta table, use:

```sql
DESCRIBE EXTENDED demo_delta_lake.dl_schema.companies;
```

The output contains the table details, including its location.

For example, the storage structure may look something like this:

```text
Unity Catalog
    └── Schemas
          └── <schema storage folder>
                └── tables
                      └── <table ID>
                            ├── _delta_log
                            │     ├── 00000000000000000000.json
                            │     ├── 00000000000000000001.json
                            │     └── 00000000000000000002.json
                            │
                            ├── part-00000-....parquet
                            └── part-00001-....parquet
```

The actual storage path and folder structure depend on the catalog and storage configuration.

## 6. Time Travel in Delta Lake

One of the useful features of Delta Lake is **Time Travel**.

Since Delta Lake maintains transaction history, we can query previous versions of a table.

### Step 1: Check table history

Use `DESCRIBE HISTORY`:

```sql
DESCRIBE HISTORY demo_delta_lake.dl_schema.companies;
```

The output contains details such as:

- Version
- Timestamp
- User
- Operation (INSERT, UPDATE, DELETE, etc.)
- Operation parameters

This helps us understand what changes were made to the table and when.

### Step 2: Query a specific version

To retrieve data from a particular version, use `VERSION AS OF`:

```sql
SELECT *
FROM demo_delta_lake.dl_schema.companies
VERSION AS OF 1;
```

This retrieves the table data as it existed at version 1.

### Step 3: Query using a specific timestamp

We can also retrieve an older version using its timestamp:

```sql
SELECT *
FROM demo_delta_lake.dl_schema.companies
TIMESTAMP AS OF '2026-11-30T10:01:57.003+00:00';
```

This retrieves the table state corresponding to that timestamp.

## 7. RESTORE – Restore a Previous Version

Delta Lake also provides a `RESTORE` command.

Instead of just querying an older version, we can actually restore the table to a previous state.

For example:

```sql
RESTORE TABLE demo_delta_lake.dl_schema.companies
TO VERSION AS OF 1;
```

We can also restore using a timestamp:

```sql
RESTORE TABLE demo_delta_lake.dl_schema.companies
TO TIMESTAMP AS OF '2026-11-30T10:01:57.003+00:00';
```

**Important things to understand about RESTORE:**

- RESTORE does not delete the existing table history.
- It creates a new transaction/version in the Delta log.
- The new version represents the restored state of the table.
- The underlying Parquet files are generally reused/ignored where possible rather than physically deleted.
- The transaction log records the files that need to be added or removed from the active table snapshot.

For example:

```text
Version 0 → Table created
Version 1 → Data inserted
Version 2 → More data inserted
Version 3 → Data updated

RESTORE TO VERSION 1

Version 4 → Restore operation committed
```

Even though we restored the table to the state of version 1, the latest version is now version 4.

We can check this using:

```sql
DESCRIBE HISTORY demo_delta_lake.dl_schema.companies;
```


**My understanding:**

Delta Lake maintains the actual data in Parquet files and uses the transaction log to keep track of which files belong to each version of the table. This is what makes reliable transactions, version history, time travel and restore possible.

RESTORE does not delete the newer versions or permanently move the table backwards. It creates a new version whose contents match the version you selected.Think of it like taking a snapshot of your table at a particular moment and making that snapshot your current state.

That's the core idea of Delta Lake RESTORE!

SELECT VERSION AS OF = Look at the past.
RESTORE = Bring the past back as the current state.


# ACID Properties in Delta Lake

## Important points

1. Transaction logs are written at the end of a transaction. A transaction is considered committed only after its transaction log entry is successfully written.
2. Readers always check the transaction log first to identify the list of Parquet files to read. The transaction log acts as the **single source of truth** for identifying active data files.

Delta Lake allows readers and writers to work concurrently while maintaining consistent data.

## Scenario 1: Concurrent Reads and Writes

Imagine we have:

- One Parquet file containing inserted data.
- Two JSON files in the `_delta_log` folder:
  - One JSON file for table creation (Version 0).
  - Another JSON file for data insertion (Version 1).

Now, suppose another data insertion takes place.

1. Delta Lake creates a new Parquet file containing the newly inserted data.
2. However, suppose the insertion fails before the transaction is successfully committed.
3. The Parquet file might have been created, but no successful transaction log entry is written for it.
4. When another reader accesses the table, Delta Lake first checks the transaction log.
5. Since the transaction log does not contain an entry adding this new Parquet file, the reader ignores it.

This ensures that readers don't see partially committed data. They continue reading the last successfully committed version of the table.

**Once the insertion is successful:**

- A new transaction log JSON file is committed.
- The new Parquet file is added to the active file list.
- Readers can now read both Parquet files.

This guarantees that readers see a consistent snapshot of the table.

## Scenario 2: Corrupt Parquet Files

## Scenario 2: Failed Parquet File Write

Imagine we already have `Parquet-1` successfully committed.

Now, a writer starts writing new data into `Parquet-2`.

1. Due to a hardware failure or some other issue, the write operation fails before the transaction is committed.
2. `Parquet-2` may be partially written or left behind, but there is no successful transaction log entry referencing it.
3. Therefore, when a reader accesses the table, it checks the transaction log and ignores `Parquet-2`.

Now, suppose another writer successfully writes the new data into `Parquet-3` instead.

- The transaction log is successfully updated to include `Parquet-3`.
- When a reader accesses the table, it reads `Parquet-1` and `Parquet-3`.
- `Parquet-2` is ignored because it was never successfully committed.

This ensures that readers only read files that are part of a successfully committed table snapshot.