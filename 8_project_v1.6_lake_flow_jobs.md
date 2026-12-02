# Databricks Lakeflow Jobs

## 1. What are Lakeflow Jobs?

Earlier, Databricks used terms like Workflows and Jobs. The current terminology is **Lakeflow Jobs**.

Until now, I have been running my project notebooks manually, one after another:

1. Ingestion – Bronze layer
2. Transformations – Silver layer
3. Further transformations – Gold layer

Instead of running each notebook manually, we can bring these notebooks together and automate their execution using Lakeflow Jobs.

**Lakeflow Jobs** is a Databricks orchestration service that helps automate and manage data workflows.

It allows us to:

- Schedule notebooks and other tasks to run automatically.
- Define dependencies between tasks (e.g. run Silver only after Bronze completes successfully).
- Handle task failures and retries.
- Monitor job execution and pipeline health.
- Manually rerun failed tasks or job runs when required.

Lakeflow Jobs is a fully managed orchestration service. We define the jobs and their execution requirements, while Databricks manages the underlying orchestration infrastructure. Serverless compute is available as an execution option.

## 2. Main Components of a Lakeflow Job

A Lakeflow Job mainly consists of three important areas:

### A. Triggers

Triggers define **when a job should run**.

Available trigger options include:

- **Manual:** Run the job whenever required.
- **Scheduled (Cron-based):** Run the job at a specific time or recurring interval.
- **File arrival:** Trigger the job when new files arrive in a specified storage location.
- **Table update:** Trigger the job when a table is updated.
- **Continuous:** Keep the job running continuously.

### B. Task Orchestration

Task orchestration defines **what needs to run and in which order**.

For example, in my Formula 1 project:

```text
Bronze Ingestion
       |
       v
Silver Transformation
       |
       v
Gold Transformation
       |
       v
Reporting
```

We can define dependencies between tasks so that:

- Silver starts only after Bronze completes successfully.
- Gold starts only after Silver completes successfully.
- If a task fails, dependent tasks can be prevented from running.

This removes the need to manually execute each notebook in sequence.

### C. Job Configuration

Job configuration contains additional settings to control and manage the job.

Some important configurations include:

- Dynamic parameters: Pass parameters dynamically to tasks.
- Notifications: Enable notifications for job success or failure.
- Git integration: Support version control by connecting jobs to Git repositories.
- Permissions and access control: Control who can view, manage and run jobs.
- Tags: Add tags for organizing jobs and tracking costs.
- Health checks: Define conditions to monitor job health.
- Queue: Control how job runs are queued when other runs are active.

## 3. How to Create a Lakeflow Job

In Databricks:

1. Go to **Jobs & Pipelines** from the left-side navigation.
2. Click **Create**.
3. Select **Job**.
4. Add the required tasks (notebooks, for example).
5. Define task dependencies.
6. Configure the trigger and other job settings.
7. Save the job.

## 4. Important Job Settings

When creating a job, the right-hand configuration section contains several important settings.

### Job Information

- **Job ID:** Unique identifier assigned to the job.
- **Creator:** User who created the job.
- **Run as:** Identity under which the job executes.
- **Description:** Description of what the job does.

### Run as – Important

The `Run as` setting determines whose identity and permissions are used when executing the job.

For example, suppose I create a job using my personal Databricks account.

If I leave the company and my account is deactivated, the job may fail because its execution identity or required permissions are no longer available.

To avoid depending on an individual employee's account, we can configure the job to run as a service principal or another appropriate identity.

This provides a more reliable approach for production jobs.

### Other Settings

- **Schedule:** Configure when the job should execute.
- **Trigger:** Choose how the job should be started.
- **Dynamic parameters:** Pass runtime parameters to the job.
- **Tags:** Add tags for cost tracking and organization.
- **Notifications:** Configure alerts for job events.
- **Health checks:** Monitor job execution against defined conditions.
- **Permissions:** Manage access to the job.
- **Queue:** Manage queued job runs.

# Lakeflow Jobs – Types of Tasks

Within a Lakeflow Job, we can create different types of tasks depending on what we want to execute.

## 1. Types of Tasks

### A. Code
Used to execute code.

Examples:
- Notebook, Python script, Spark Submit, Clean Room Notebook

### B. SQL
Used to execute SQL-related tasks.

Examples:
- SQL Query, SQL File, SQL Alert

### C. Data Transformation
Used for data transformation and pipeline development.

Examples:
- Lakeflow Spark, Declarative Pipelines, dbt

### D. Control Flow
Used to control the execution flow of a job.

Examples:
- If/Else: Execute tasks conditionally.
- For Each: Repeat a task for multiple input values.
- Run Job: Trigger another existing job as part of the current job.

## 2. Task Configuration

Each task has its own configuration and properties.

Some important settings include:

- **Source:** Define where the task's code or query comes from.
- **Dependencies:** Define which tasks must complete before this task runs.
- **Libraries:** Add required libraries and dependencies.
- **Compute:** Choose the execution environment, such as serverless jobs compute or other available compute options.
- **Retries:** Configure how many times a failed task should be retried.
- **Notifications:** Configure notifications for task events.
- **Metric thresholds:** Define thresholds to monitor task performance and health.

# Lakeflow Jobs – Scheduling and Triggers

## 1. Pipeline Setup

- Added the Gold notebooks to the Lakeflow Job.
- Current data flow:

  `Landing (Volume) → Bronze → Silver → Gold`

- Created all the required tasks and configured task dependencies so that each layer runs in the correct order.

## 2. Scheduling a Lakeflow Job

A Lakeflow Job can be scheduled in different ways:

- **Simple:** Predefined schedules such as daily, weekly or monthly.
- **Advanced:** Cron-based scheduling, where we can define the exact execution time and frequency.
- **SQL-based:** Schedule using a SQL-based schedule.

When a job is launched through a schedule, the **Launch** column in the Runs page shows `by Scheduler` or if we run it manually it shows `Manually`.

## 3. Different Job Triggers

Apart from scheduling, a Lakeflow Job can also be triggered by different events:

- **Scheduled:** Runs at a predefined time or frequency.
- **File Arrival:** Runs when new files arrive in a monitored location.
- **Table Update:** Runs when a monitored table is updated.
- **Continuous / other job triggers:** Jobs can also be configured to run continuously or based on the completion of another job, depending on the supported trigger configuration.

The Launch column in the Runs page identifies the trigger responsible for starting the run, for example:
- `By Scheduler`
- `By File Arrival`
- `By Table Update`
- `Manually`

## 4. File Arrival Trigger

Sometimes, a batch ingestion process depends on multiple files arriving in the Landing layer.

Instead of triggering the pipeline whenever each individual file arrives, we can use a separate **events folder** inside the Landing volume.

My setup:

- Created an `events` folder inside the Landing volume.
- Uploaded a blank `.txt` file to this folder as a test.
- Configured a File Arrival trigger on this folder.

### How this works in practice

1. Multiple source files arrive in the Landing folder.
2. Once all files have arrived and the batch ingestion is complete, a final flag file is uploaded into the `events` folder.
3. The File Arrival trigger detects the new flag file.
4. The Lakeflow Job starts processing the batch.

**Industry practice:** Instead of a simple blank text file, production systems commonly use a marker/flag file containing information such as batch ID, date, timestamp or other batch metadata.

### AWS File Events Configuration

For File Arrival triggers, Databricks can use AWS S3 File Events instead of repeatedly scanning the S3 folder.

The event flow:

`S3 → SNS → SQS → Databricks File Events → Lakeflow Job`

- S3 detects the new file.
- SNS publishes the notification.
- SQS holds the notification message.
- Databricks consumes the event and evaluates the File Arrival trigger.

For this to work, the IAM role associated with the Databricks storage credential needs additional permissions to configure and manage the required AWS notification resources.

After updating the IAM policy, test the external location connection in Databricks and verify that File Events Read is successful.

**Note:** Files uploaded directly into the underlying S3 location should also be visible through the external volume, provided they are uploaded under the volume's mapped storage path. No separate file synchronization is required.

## 5. Table Update Trigger

A Lakeflow Job can also be triggered whenever a monitored Delta table is updated.

My setup:

- Created a separate schema called `control_table_update`.
- Created a Delta table called `batch_load_events`.
- Inserted a record into the table to test the Table Update trigger.
- Configured the Lakeflow Job to monitor this table.

Whenever a qualifying update occurs on the monitored table, the trigger can initiate the pipeline.

## 6. Trigger Evaluation Frequency

For File Arrival and Table Update triggers, Databricks evaluates the trigger conditions periodically.

In my current setup, the evaluation interval is approximately every 1 minute.

This means the pipeline may not start immediately when a file arrives or a table changes. It starts after the trigger detects a qualifying event during evaluation.