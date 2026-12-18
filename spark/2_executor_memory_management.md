# Spark Executor Memory Management

## 1. What is Executor Memory?

When a Spark application runs, the Driver distributes tasks to multiple Executors.

Executors are responsible for:
- Executing transformations.
- Processing partitions of data.
- Performing joins, aggregations and sorting.
- Caching/persisting data.
- Writing the processed data.

Executor memory is the memory allocated to an Executor to perform these operations.

It consists of four components:

1. JVM Heap Memory
2. Off-Heap Memory
3. Memory Overhead
4. PySpark Memory

---

## 2. Executor Memory Components

### A. JVM Heap Memory

- Main memory area used by the Executor's JVM.
- Stores objects required for processing data.
- Used for transformations, joins, aggregations, sorting and caching.

### B. Off-Heap Memory

- Memory allocated outside the JVM Heap.
- Not managed by the JVM garbage collector.
- Used for certain memory-intensive operations and native memory processing.
- Disabled by default (0).

Can be configured using:

```python
spark.memory.offHeap.enabled
spark.memory.offHeap.size
```

### C. Memory Overhead

- Additional memory allocated beyond JVM Heap.
- Used for JVM threads, native libraries, network buffers and other non-heap requirements.
- Also accommodates Python worker memory when a separate PySpark memory allocation is not configured.

Default overhead is commonly calculated as:

```text
10% of spark.executor.memory
OR
384 MB
(whichever is higher)
```

Example:

If:

```python
spark.executor.memory = 10g
```

Then:

```text
JVM Heap Memory       = 10 GB
Memory Overhead       =  1 GB
                         ------
Total                 = 11 GB
```

### D. PySpark Memory

- Memory allocated for Python worker processes.
- Used when Spark executes Python code such as Python UDFs.
- By default, a separate PySpark memory allocation is not configured (effectively 0).
- When not separately configured, Python worker memory is generally accounted for within the executor's memory overhead.

Configuration:

```python
spark.executor.pyspark.memory
```

---

## 3. JVM Heap Memory Division

Now let's understand how JVM Heap memory is divided internally.

JVM Heap Memory is divided into three parts:

1. Reserved Memory
2. Spark Memory (Unified Memory Pool)
3. User Memory

### Example: Assume JVM Heap = 10 GB

#### A. Reserved Memory

- Fixed amount of approximately 300 MB.
- Reserved for Spark's internal operations.
- Not available for normal user data processing.

#### B. Spark Memory (Unified Memory Pool)

- Default: 60% of the memory remaining after Reserved Memory.
- Used for execution and storage operations.
- Can be configured using:

```python
spark.memory.fraction
```

Default value = 0.6 (60%) (total-300MB).

#### C. User Memory

- Default: 40% of the memory remaining after Reserved Memory.
- Used for user-defined data structures, UDF-related objects and other application-level allocations.

Default value = 0.4 (40%) (total-300MB).


### Memory Calculation

```text
JVM Heap Memory = 10 GB

Reserved Memory = 300 MB

Remaining Memory = 10 GB - 300 MB

Spark Memory = 60% of remaining memory

User Memory = 40% of remaining memory
```

So conceptually:

```text
                 JVM HEAP MEMORY
                       |
          +------------+------------+
          |            |            |
       Reserved     Spark         User
       Memory       Memory        Memory
       300 MB        60%           40%
                      |
               Unified Memory Pool
```

---

## 4. Unified Memory Pool Division

Now let's understand Spark Memory (Unified Memory Pool).

It is divided into two main areas:

1. Storage Memory
2. Execution Memory

By default:

- Storage Memory = 50%
- Execution Memory = 50%

Configuration:

```python
spark.memory.storageFraction
```

Default value = 0.5 (50%).

### A. Storage Memory

Used for:
- Caching DataFrames.
- Persisting RDDs.
- Storing cached data blocks.
- Storing certain broadcast blocks.

Think of Storage Memory as long-term memory used to keep reusable data in memory.

### B. Execution Memory

Used for:
- Joins.
- GroupBy operations.
- Aggregations.
- Sorting.
- Shuffle operations.

Think of Execution Memory as working memory required while Spark processes data.

### Memory Structure

```text
                 JVM HEAP MEMORY
                       |
          +------------+------------+
          |            |            |
       Reserved     Spark         User
       Memory       Memory        Memory
       300 MB        60%           40%
                      |
              UNIFIED MEMORY POOL
                      |
             +--------+--------+
             |                 |
          Storage           Execution
          Memory             Memory
           50%                 50%
        (Caching)          (Processing)
```

**Remember:**

- `spark.memory.fraction` controls the Unified Memory Pool.
- `spark.memory.storageFraction` controls the Storage Memory region within the Unified Memory Pool.

---

## 5. Important Concept: Storage and Execution Memory Are Flexible

The boundary between Storage Memory and Execution Memory is flexible.

This means both can borrow unused memory from each other.

However, they do not have equal eviction authority.

**Execution Memory has priority over Storage Memory.**

Let's understand this with four scenarios.

### Scenario 1: Execution Memory needs more space

Suppose:
- Execution Memory is full.
- Storage Memory has unused space.

What happens?

Execution Memory can borrow the unused space from Storage Memory.

Example:

```text
Storage Memory:
50% allocated
20% used
30% free

Execution Memory:
50% allocated
50% used
```

Execution needs more memory.

It can use the 30% unused Storage Memory space.

### Scenario 2: Execution Memory needs even more space

Suppose:
- Execution Memory is full.
- It has already borrowed all the available unused Storage Memory.
- It still needs more memory.

What happens?

Execution Memory can evict cached data from Storage Memory using the LRU (Least Recently Used) approach.

LRU means the least recently used cached data is removed first.

Why?

Because Execution Memory has priority over Storage Memory.

Example:

```text
Execution Memory = Full

Storage Memory:
- Some space is occupied by cached data.
- Execution needs additional memory.

Result:
Spark evicts cached data to free up memory.
```

### Scenario 3: Storage Memory needs more space

Suppose:
- Storage Memory is full.
- Execution Memory has unused space.

What happens?

Storage Memory can borrow the unused space from Execution Memory.

Example:

```text
Storage Memory:
50% allocated
50% used
0% free

Execution Memory:
50% allocated
20% used
30% free
```

Storage Memory can use the 30% unused Execution Memory space.

### Scenario 4: Storage Memory needs more space but Execution Memory is using everything

Suppose:
- Storage Memory is full.
- It has already borrowed all available unused Execution Memory.
- It still needs more memory.

What happens?

Storage Memory cannot evict Execution Memory data.

Why?

Because Storage Memory does not have the authority to evict Execution Memory.

Instead, it evicts its own cached data using the LRU approach.

### Summary of the Four Scenarios

| Scenario | What happens? |
|---|---|
| Execution needs memory and Storage has free space | Execution borrows Storage space |
| Execution needs more and Storage is occupied | Execution can evict cached Storage data (LRU) |
| Storage needs memory and Execution has free space | Storage borrows Execution space |
| Storage needs more and Execution is occupied | Storage evicts its own cached data (LRU) |


---

## 6. Executor Out of Memory (OOM)

Executor OOM happens when an Executor does not have enough memory to complete its processing tasks.

One important concept to understand here is **Data Spill**.

### What is Data Spill?

When Spark performs operations such as:
- GroupBy
- Joins
- Sorting
- Aggregations

It needs temporary memory to process intermediate data.

What happens when the required memory exceeds the available Execution Memory?

Spark can spill intermediate data to disk.

Data Spill means:

Instead of keeping all intermediate processing data in memory, Spark writes some of it to disk temporarily.

This frees up memory so that processing can continue.

**Remember:** Disk is slower than memory, but it provides additional space for intermediate processing.

### Example: Normal Data Distribution

Suppose we have:
- A table containing millions of rows.
- Columns: `id`, `category`.
- Executor has 1 GB of available memory for processing.

We perform:

```python
df.groupBy("category").count()
```

Spark distributes the data across partitions.

Suppose the processing memory requirements are:

```text
Partition 1 = 300 MB
Partition 2 = 300 MB
Partition 3 = 300 MB

Total = 900 MB
```

Since the required memory is within the available 1 GB, Spark can process the data without spilling.

### What if we have more data?

Suppose the processing requires:

```text
Partition 1 = 300 MB
Partition 2 = 300 MB
Partition 3 = 300 MB
Partition 4 = 300 MB

Total = 1.2 GB
```

But available processing memory is only 1 GB.

What happens?

Spark can spill some intermediate data to disk.

This frees up memory and allows processing to continue.

This is called **Data Spill**.

---

## 7. When Does Executor OOM Still Happen If Data Spill Is Allowed?

This is where Data Skew comes into the picture.

### What is Data Skew?

Data Skew happens when data is distributed unevenly across partitions.

Some partitions contain significantly more data than others.

Let's understand with an example.

Suppose we have a table with millions of rows:

| id | category |
|---|---|
| 1 | A |
| 2 | A |
| 3 | A |
| 4 | B |
| 5 | C |
| 6 | A |

We perform:

```python
df.groupBy("category").count()
```

Spark distributes data across partitions to perform the aggregation.

Imagine the data is highly skewed:

```text
Partition 1 = 200 MB
Partition 2 = 200 MB
Partition 3 = 1.5 GB
```

Available Executor processing memory = 1 GB.

Partition 3 has significantly more data than the other partitions.

This creates a problem.

### Why can this cause OOM?

Even though Spark supports spilling data to disk, spilling does not guarantee that every operation can complete successfully.

Some operations can spill intermediate data, but they may still need memory for:
- Processing individual records.
- Building in-memory data structures.
- Maintaining hash tables.
- Managing large objects.
- Executing user-defined code.

If a task requires more memory than it can obtain, even with spilling, the Executor can run out of memory.

**Important:** A large partition does not automatically cause OOM. Spark can process many large partitions using spillable operators. The problem occurs when the task's memory requirements exceed what Spark can manage.

---

## 8. How to Handle Data Skew and Executor OOM?

Two common approaches:

### A. Increase Executor Memory

Increase the available memory allocated to the Executor.

For example:

```python
spark.executor.memory = 4g
```

This gives the Executor more JVM Heap memory.

However, increasing memory alone may not solve severe data skew.

### B. Eliminate Data Skew (Recommended)

Redistribute the data more evenly across partitions.

Two common techniques:

**1. Repartitioning**

```python
df.repartition(10, "category")
```

This redistributes data based on the specified column.

Note: If a particular category has a very large number of records, repartitioning by that same category may not eliminate the skew.

**2. Salting**

Salting means adding an additional key to distribute records belonging to a heavily skewed category across multiple partitions.

For example:

Instead of grouping everything under category A, we temporarily split it:

```text
A_1
A_2
A_3
A_4
```

This distributes the heavy category across multiple partitions.

After the first aggregation, we remove the salt and perform a second aggregation to get the final result.

Salting is particularly useful for handling skewed joins and aggregations.

---

