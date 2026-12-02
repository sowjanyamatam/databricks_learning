# Loading Data from Silver to Gold Layer

## 1. Why Do We Need a Gold Layer?

The purpose of the Gold layer is to prepare data for analytical and reporting requirements.

In the Silver layer, data is cleaned, standardized and transformed, but it is still generally structured around the source data.

When business users want to answer analytical questions, they should not have to understand the underlying source tables, their relationships or how the data is structured. Instead, data should be organized around **business requirements and analytical questions**.

The Gold layer helps us move from:

- **Data Processing → Data Modeling**
- **Source-oriented data → Business-oriented data**
- **Cleaned data → Analytics-ready data**

This is where dimensional modeling and reporting-oriented transformations take place.

## 2. Dimensional Modeling

Dimensional modeling is a way of organizing data to make it easier for business users to query and analyze.

It mainly consists of two types of tables:

### A. Fact Tables

Fact tables contain measurable business events or transactions.

They generally contain:
- Measures and metrics that can be analyzed.
- Foreign keys connecting to dimension tables.
- Records representing events or transactions.

### B. Dimension Tables

Dimension tables provide context about the events or transactions stored in fact tables.

They contain descriptive information that helps users understand and analyze the facts.

For example, dimensions can provide information about drivers, constructors, races, etc.

## 3. Dimensional Modeling in My Formula 1 Project

For my Formula 1 project, I am creating the following Gold tables:

**Fact table:**
- `fact_session_result`

**Dimension tables:**
- `dim_drivers`
- `dim_constructors`
- `dim_races`

### A. Fact Table – fact_sessions_result

I have two source tables in Silver:
- Race Results
- Sprint Results

One approach would be to create two separate fact tables:
- `fact_race_results`
- `fact_sprint_results`

And then join them whenever we need to analyze both race and sprint results.

However, since both tables have the same granularity and similar column structures, I decided to combine them into a single fact table.

I used `UNION BY NAME` to combine the Race Results and Sprint Results data.

I also introduced an additional column called `session_type`:

- `race` – When the record comes from the Race Results table.
- `sprint` – When the record comes from the Sprint Results table.

This helps distinguish between the two types of sessions within the same fact table.

**Granularity:**

Each record represents one driver's result in one race or sprint session.

I also added some derived columns based on the finishing position and points:

- `is_win` – Indicates whether the driver won the session.
- `is_podium` – Indicates whether the driver finished in a podium position.
- `has_points` – Indicates whether the driver scored points.

These additional columns make analytical queries easier.

### B. Dimension Table – dim_races

For the races dimension, I combined information from two Silver tables:

- Races
- Circuits

I joined both tables using their common key.

After joining, I removed unnecessary columns and retained the information required for analytical purposes.

The resulting DataFrame was saved as `dim_races`.

### C. Dimension Table – dim_constructors

For the constructors dimension, I created an additional lookup/reference table called `nationality_region` in the Gold schema.

This lookup table maps a nationality to its corresponding region (continent).

I joined the constructors data with this reference table using nationality.

This adds additional geographical context to the constructors dimension.

The resulting DataFrame was saved as `dim_constructors`.

### D. Dimension Table – dim_drivers

Similar to the constructors dimension, I joined the drivers data with the `nationality_region` reference table using nationality.

This adds the corresponding geographical region to each driver's information.

The resulting DataFrame was saved as `dim_drivers`.

## 4. Final Gold Layer Structure

The Gold layer now contains the following tables:

| Table | Purpose |
|---|---|
| `fact_sessions_result` | Contains race and sprint session results, along with measures and derived columns. |
| `dim_drivers` | Contains driver details and geographical context. |
| `dim_constructors` | Contains constructor details and geographical context. |
| `dim_races` | Contains race and circuit information. |
| `national_region` | Lookup/reference table mapping nationality to geographical region. |