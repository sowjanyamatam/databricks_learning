# Spark Driver Memory Management

## 1. What is Driver Memory?

When a Spark application runs, memory is allocated to the **Driver process**.

The Driver coordinates the Spark application by:
- Creating the execution plan (DAG).
- Scheduling tasks.
- Tracking stages and task execution.
- Managing metadata and communication with executors.

Driver memory has two main parts:

1. JVM Heap Memory
2. Memory Overhead

---

## 2. JVM Heap Memory

JVM Heap is the main memory area used by the Driver's JVM (Java Virtual Machine).

It stores:
- DAG (Directed Acyclic Graph).
- Metadata (RDD lineage, stage plans).
- Broadcast variable metadata.
- Task scheduling information.
- Other objects created by driver-side code.

Think of JVM Heap as the Driver's main working memory.

---

## 3. Driver Memory Overhead

Memory Overhead is the additional memory allocated beyond JVM Heap memory.

It is used for:
- JVM threads and thread stacks.
- Shared/native libraries.
- Off-heap memory buffers.
- Network communication buffers (e.g., Netty).
- Native code execution.

Think of it as extra memory required by the Driver apart from its main JVM Heap.

### Example

Suppose we configure:

```python
spark.driver.memory = 10g
```

This means we allocate **10 GB of JVM Heap memory**.

Spark commonly calculates the default memory overhead as:

```text
10% of JVM Heap OR 384 MB = spark.driver.memoryOverhead
(whichever is higher)
```

For example:

```text
JVM Heap Memory       = 10 GB
Memory Overhead       =  1 GB
                         ------
Total Driver Memory   = 11 GB
```

**Note:** The exact overhead calculation and allocation can vary depending on the Spark deployment environment and platform.

---

## 4. Driver Out of Memory (OOM)

Driver Out of Memory happens when the Driver requires more memory than is available.

Common causes:

### A. Collecting too much data to the Driver

```python
df.collect()
```

- Data is processed across multiple executors.
- When we call `collect()`, ALL rows from the DataFrame are brought back to the Driver.
- The Driver must hold the returned data in memory.
- If the DataFrame is very large, the Driver can run out of memory.

**Remember:** `collect()` brings all the data to the Driver. Avoid using it on large DataFrames.

### B. Using display() or show()

```python
df.show()
display(df)
```

- `show()` displays only a limited number of rows (20 by default).
- `display()` in Databricks retrieves a limited result for visualization.
- They do NOT collect the entire DataFrame like `collect()`.

Therefore, they are generally safer than `collect()`.

### C. Broadcasting very large data

- Broadcasting sends a copy of a small table to executors so they can use it locally during a join.
- The Driver coordinates and prepares the broadcast data.
- If the broadcast dataset is too large, it can put pressure on Driver memory.
- Broadcast data also consumes memory on executors.

**Remember:** Broadcasting is intended for relatively small datasets, not huge tables.

---

## 5. How to Avoid Driver OOM

- Avoid using `collect()` on large DataFrames.
- Use `show()` or `display()` to inspect sample data.
- Apply filters or aggregations before collecting results.
- Broadcast only small datasets.
- Increase Driver memory if the workload genuinely requires it.

---