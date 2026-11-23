## Databricks Utilities (`dbutils`)

**Databricks Utilities (`dbutils`)** is a collection of built-in utilities that provides convenient functions for interacting with the **Databricks environment** from within a notebook.

It can be thought of as being **similar to a Python library**, in the sense that it provides ready-made functionality. However, `dbutils` is **specific to Databricks** and is used to interact with Databricks features and the surrounding environment.

Different types of tasks can be performed using `dbutils` within the same notebook.

### Common Databricks Utilities

Some commonly used utilities include:

* **File System (`dbutils.fs`)** – interact with files and directories.
* **Secrets (`dbutils.secrets`)** – securely access secrets such as passwords, tokens, and keys.
* **Widgets (`dbutils.widgets`)** – create input parameters for notebooks and pass values into notebooks at runtime.
* **Notebook (`dbutils.notebook`)** – run one notebook from another and pass parameters between notebooks.
* **Workflow utilities (`dbutils.jobs`)** – access information about the current job/workflow run.

`dbutils` can be used from **Python, Scala, and R** notebooks. It is not directly available as a `dbutils` API in SQL cells.

- When we use `dbutils` instead of the `%fs` magic command, the output is returned as a **Python list of file information objects**. This allows us to use Python to further process the result, such as counting the number of files, filtering the files, or performing other operations.


To get help on `dbutils` utilities, we can use:

* `dbutils.help()` → lists available `dbutils` utilities.
* `dbutils.fs.help()` → shows available file system commands.
* `dbutils.fs.help("cp")` → shows help for the specific `cp` (copy) command.


### For detailed examples of each utility, refer to the temp notebook created.
"/Workspace/Users/sowjanya.matam.273@gmail.com/DataBricks MyLearning"


