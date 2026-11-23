## Databricks Compute

**Compute** is the infrastructure used to run our code and process data in Databricks, such as **Python, SQL, and PySpark** code.

In Databricks, the terms **compute** and **cluster** are sometimes used interchangeably, but technically they are not exactly the same:

* **Compute** is the broader concept of the resources used to run workloads.
* A **cluster** is one type of compute resource that consists of a **driver** and one or more **worker nodes**.

### Driver and Workers

A cluster generally consists of:

* **Driver** – coordinates and manages the execution of the Spark job. It creates the execution plan and coordinates the workers.
* **Workers** – execute the actual tasks and process the data.

Simple way to remember:

> **Driver = Manager**
> **Workers = Do the work**

## Types of Databricks Compute

### 1. Serverless Compute

* **On-demand** compute managed by Databricks.
* We do not need to provision or manage the underlying infrastructure.
* We are generally charged based on usage while the workload is running.
* Provides less infrastructure-level customization compared to classic compute.
* Databricks increasingly uses serverless compute for many workloads because it reduces infrastructure management.

### 2. Classic Compute

Classic compute requires us to configure and manage the compute resources.

For example, we may specify:

* Databricks Runtime version
* VM/instance type
* Number of workers
* Autoscaling settings
* Other cluster configurations

Classic compute can be divided into two common types:

#### All-Purpose Compute

* Used mainly for **interactive workloads**, such as developing and testing notebooks.
* Can be used for multiple notebooks and users, depending on the configuration and permissions.
* We manually start and stop the compute.
* It can be terminated when it is no longer needed.

#### Job Compute

* Used for running a **specific job/workflow**.
* Compute is started when the job runs.
* After the job finishes, the compute is automatically terminated.
* This avoids keeping compute running when there is no workload.
* It is primarily intended for automated workloads rather than interactive development.


## Databricks Cluster Configuration

When creating a cluster, we can configure several settings that control **how the cluster runs, who can use it, and how much compute it uses**.

### 1. Single Node vs Multi-Node

#### Single Node

* Has **only one node** and does not have separate worker nodes.
* The node performs both the **driver** and **data-processing** work.
* There is **no distributed processing across multiple worker nodes**.
* Suitable for small workloads, development, testing, or workloads that do not require distributed processing.

#### Multi-Node

* Has **one driver node** and one or more **worker nodes**.
* The driver coordinates the work, while workers execute tasks and process data.
* Data processing can be **distributed across multiple workers**.
* Suitable for larger workloads that benefit from distributed processing.

> **Single Node → 1 node**
> **Multi-Node → 1 driver + multiple workers**

### 2. Access Mode

Access mode controls **who can use the compute and how workloads are isolated**.

#### Dedicated

* Compute is assigned to a **single user**.
* Supports languages such as **Python, Scala, SQL, and R**.
* Provides a more isolated environment for the user.

#### Standard

* Compute can be **shared by multiple users**.
* Supports **Python, Scala, and SQL**.
* Uses isolation mechanisms to help keep users' workloads separate.

### 3. Auto Termination

Auto termination automatically stops the cluster after it has been **idle for a specified amount of time**.

For example:

```text
Auto termination = 30 minutes

No workload for 30 minutes
        ↓
Cluster automatically terminates
```

This helps avoid paying for compute that is not being used.

### 4. Autoscaling

Autoscaling automatically adjusts the **number of worker nodes** based on workload requirements.

We normally configure:

* **Minimum workers** – the minimum number of workers the cluster should have.
* **Maximum workers** – the maximum number of workers the cluster can scale up to.

Example:

```text
Minimum workers = 2
Maximum workers = 8

Low workload
→ 2 workers

High workload
→ cluster can scale up
→ 4 → 6 → 8 workers
```

When the workload decreases, the cluster can also scale the workers back down.

**Purpose:** Improve resource utilization and avoid manually changing the number of workers.

### 5. Databricks Runtime

Databricks Runtime is the software environment installed on the compute.

It includes components needed to run workloads, such as **Apache Spark and Databricks-specific functionality**.

Common options include:

* **Databricks Runtime** – for general data engineering and analytics workloads.
* **Databricks Runtime ML** – includes additional libraries and capabilities for machine learning workloads.

### 6. VM / Instance Type

The VM type determines the **hardware resources available to each node**, such as CPU, memory, and storage.

Common categories include:

* **General Purpose** – balanced CPU and memory.
* **Compute Optimized** – more CPU relative to memory; useful for CPU-intensive workloads.
* **Memory Optimized** – more memory; useful for memory-intensive workloads.
* **Storage Optimized** – optimized for workloads that require high local storage performance.
* **GPU Optimized**

The appropriate VM type depends on the workload.

### 7. Cluster Policy

A **cluster policy** is a set of rules that controls **which cluster configurations users are allowed to choose**.

For example, an organization can restrict:

* VM/instance types
* Maximum number of workers
* Runtime versions
* Auto-termination settings
* Other cluster configurations

The main purpose is to provide **governance and standardization** and help control **compute costs**.

Example:

```text
Without policy:
User → can create a very large/expensive cluster

With policy:
User → limited to approved configurations
     → maximum workers = 10
     → auto-termination required
```

So, think of **cluster policy as guardrails for creating compute**.

### Terminating the cluster means - the cluster configurations will still be stored but the Virtual Machines allocated to this cluster are freed up so, we will no more be charged from then.

###  -> Generally we disbale autoscaling for streaming worllokads, as scaling up the clusters can introduce delays - check on this.
### -> Quota exceeded error while creating a cluster – occurs when the selected VM/instance family does not have enough available CPU cores (vCPUs) in the selected region or account quota.
