## Databricks Notebooks

A **Databricks Notebook** is an interactive development environment, similar to a **Jupyter Notebook**, that allows us to write and execute code.

A notebook contains a collection of **cells**, and each cell can contain code or other commands.

### Creating and Running a Notebook

* Notebooks can be created from the **Workspace** section.
* Before executing the cells, we attach the notebook to **Databricks Compute**.
* The code in the notebook is then executed using the attached compute.
* Different cells can contain different types of code, such as Python, SQL, Scala, or R.


## Magic Commands

**Magic commands** are special commands in Databricks that start with `%`.

They are used to perform specific actions, such as switching the language of a cell or executing Databricks-specific commands.

Common magic commands include:

| Magic Command | Purpose                                               |
| ------------- | ----------------------------------------------------- |
| `%python`     | Run Python code                                       |
| `%sql`        | Run SQL code                                          |
| `%scala`      | Run Scala code                                        |
| `%r`          | Run R code                                            |
| `%md`         | Create Markdown content                               |
| `%sh`         | Run shell commands                                    |
| `%fs`         | Work with files using Databricks File System commands |
| `%pip`        | Install Python packages                               |
| `%run`        | Run another notebook                                  |


%run command -  allows commonly used code or functions to be maintained in a separate notebook and reused by other notebooks.

## Notebook Features

Databricks notebooks provide several useful features:

* **Version History** – allows us to view and restore previous versions of a notebook.
* **Scheduling** – notebooks can be scheduled to run automatically as part of a Databricks Job.
* **Multiple Languages** – a notebook can work with languages such as Python, SQL, Scala, and R.
* **Interactive Execution** – cells can be executed individually, making notebooks useful for development, testing, and exploration.


## Databricks Notebook Debugging

Databricks Notebook Debugging helps us **find and troubleshoot errors in Python code** by allowing us to execute the code step by step and inspect what is happening during execution.

> **Availability:** Notebook debugging is available for **Databricks Runtime 13.3 LTS and above** and is supported for **Python cells**.

### How to Enable Debugging

Go to:

**Settings → Developer → Enable notebook debugging**

### Debugging Process

1. **Set a breakpoint** on a line where we want the execution to pause.
2. Run the notebook/cell.
3. When execution reaches the breakpoint, we can **step through the code line by line**.
4. We can inspect the values of variables while the code is paused.
5. Debug console

### Variable Explorer

The **Variable Explorer** allows us to inspect the variables currently available during debugging, including their values and types.

### Debug Console

The **Debug Console** allows us to temporarily execute or modify expressions while the debugger is paused. This is useful when we want to test something quickly without permanently changing the notebook code.

### Step Into / Step Out

* **Step Into** – enters a function and allows us to debug the code inside that function. We can inspect its local variables and execution step by step.
* **Step Out** – finishes the current function and returns to the calling code.

