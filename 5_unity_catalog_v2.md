## Unity Catalog – Metastore

### 1. Metastore and Workspace Relationship

The Unity Catalog hierarchy:

```text
Metastore
    ↓
Catalog
    ↓
Schema
    ↓
Tables / Views / Functions / Volumes etc.
```

A **Metastore** is the top-level container in Unity Catalog. It stores metadata about data assets and the permissions that govern access to them.

Important points:

- Unity Catalog follows a **one-metastore-per-region** model within a Databricks account.
- A metastore is associated with a particular cloud region (AWS, Azure, or GCP).
- Multiple Databricks workspaces in the same region can be assigned to a single metastore.
- Each workspace must be assigned to exactly one metastore.
- Workspaces connected to the same metastore can share data assets and centrally managed permissions, subject to access privileges.

### 2. How Do We Organize Data Using Catalogs and Schemas?

We can use catalogs and schemas to organize data based on environments, business domains, or teams.

For example:

```text
Metastore (AWS - us-east-2)
    |
    |--- Workspace 1
    |--- Workspace 2
    |--- Workspace 3
    |
    ├── Development_Catalog
    |       ├── Sales_Schema
    |       └── Customer_Schema
    |
    ├── QA_Catalog
    |       ├── Sales_Schema
    |       └── Customer_Schema
    |
    └── Production_Catalog
            ├── Sales_Schema
            └── Customer_Schema
```

This is just one possible organizational approach. We can also organize catalogs by business domains (Sales, Finance, HR, etc.) and use schemas to separate environments or data layers.

### 3. How Is a Metastore Created and Assigned?

Earlier, metastore creation and workspace assignment were generally manual administrative tasks.

The process involved:

1. Logging into the Databricks Account Console.
2. Navigating to the Catalog section.
3. Creating a metastore and specifying its cloud region.
4. Configuring cloud storage access for managed storage, if required.
5. Assigning one or more Databricks workspaces to the metastore.

This process was applicable to both AWS and Azure Databricks.

### 4. Automatic Metastore Creation for Newer Accounts

Databricks started automatically enabling Unity Catalog for new workspaces on **November 8, 2023** (with a gradual rollout).

For newer Databricks accounts and workspaces:

- Databricks automatically creates a Unity Catalog metastore.
- The workspace is automatically assigned to the metastore in its region.
- We generally do not need to manually create and assign a metastore.

Older workspaces that were not automatically enabled may still require manual metastore creation and assignment.

### 5. Understanding Metastore in My Databricks Free Edition Account

In my case, I created a Databricks Free Edition account and accessed the workspace directly, without connecting my personal AWS account.

When I execute the following command in a notebook:

```sql
SELECT CURRENT_METASTORE();
```

I get an output similar to:

```text
aws:us-east-2:71a8cf2a-ab36-xxxx
```

This represents the **Unity Catalog metastore identifier**.

The format is:

```text
<cloud>:<region>:<UUID>
```

For example:

- `aws` – cloud provider
- `us-east-2` – AWS region
- Remaining UUID – unique identifier of the metastore

**What does this mean in my setup?**

- Databricks has automatically provided a workspace and enabled Unity Catalog.
- The metastore is associated with the AWS cloud region shown in the identifier.
- I can create catalogs, schemas, tables, and volumes under this metastore, subject to the available permissions.
- The managed storage used by my workspace is provided through the Databricks-managed environment, rather than being a bucket that I created in my personal AWS account.
- I can interact with my data through Databricks, but I do not automatically get direct access to the underlying S3 bucket through my personal AWS Management Console.


If I want to use my own S3 buckets, I need to configure the appropriate cloud storage integration using Unity Catalog, including storage credentials and external locations.

### Manually Creating a Unity Catalog Metastore

If a metastore is not automatically created for a Databricks workspace, we can create one manually through the **Databricks Account Console**.

**Steps:**

1. Log in to the Databricks Account Console.
2. Navigate to the **Catalog** section.
3. Select **Create Metastore**.
4. Provide the required details:
   - Metastore name
   - Cloud region
   - Managed storage location (if required)
5. Create the metastore.
6. Once created, go to the workspace assignment section and attach the required Databricks workspaces to the metastore.

**Note:** The workspace and metastore must be in the same cloud region to be assigned to each other.