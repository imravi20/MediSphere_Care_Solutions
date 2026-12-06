# MediSphere Care Solutions : An End-to-End Metadata-Driven Data Engineering Project

MediSphere Care Solutions stores its **patient, doctor, and hospital records** in its own internal system. Along with this, it receives **daily lab results and insurance details** from external partners as flat files. Currently, combining these two sources is a manual process, and matching data between systems that were not designed to work together is slow and error-prone.

This creates three main problems. Patient records, lab results, and insurance data are stored in **separate places** and are not automatically connected. Whenever a new hospital, doctor, or partner file is added, there is no standard process to bring it into the reporting pipeline, so each new addition has to be handled manually. Also, there is **no proper tracking of pipeline runs or failures**. As a result, reports can become outdated without anyone noticing until the data is already incorrect.

## Business Use Cases

1. **Patient Data Integration (Patient 360):** Patient, hospital, lab, and insurance data are stored in different systems. The project integrates these sources to create a **unified patient view**, making it easier to access complete patient information in one place.

2. **Metadata-Driven Data Ingestion:** Whenever a new hospital, doctor, or partner data source is added, creating a separate pipeline every time is time-consuming. The project uses **metadata-driven pipelines** to dynamically process new tables and files with minimal code changes.

3. **Incremental Data Loading:** Loading all records every day wastes time and processing resources. The project supports **Full Load, Append, and Merge** strategies to process data efficiently and avoid unnecessary reloads.

4. **Pipeline Monitoring and Alerting:** Pipeline failures can go unnoticed, resulting in outdated reports. The project maintains **audit logs** to track pipeline execution and uses automated **email notifications** to inform the team about pipeline success or failure.

## Solution Approach

The project solves these problems by building a **metadata-driven data ingestion and transformation framework** using **Azure Data Factory and Azure Databricks**.

### 1. One Reusable Pipeline Driven by Metadata

A single Azure Data Factory pipeline handles data ingestion from all sources, including PostgreSQL tables and CSV files. It uses metadata stored in a SQL control table to decide what data to load and how to load it. Whenever a new table or partner file is added, we only need to add a new entry to the control table instead of creating a separate pipeline. The framework supports both **Full Load and Incremental Load** using watermarks.

### 2. Standard Bronze – Silver – Gold Architecture

After ingestion, data moves through three standard layers in Databricks, regardless of its source. The **Bronze layer** stores the raw data as received without modifying it. The **Silver layer** cleans, standardizes, and maintains the latest version of the data. The **Gold layer** contains business-ready tables prepared for reporting and analysis.

### 3. Built-in Auditing and Email Alerts

Every pipeline execution is tracked in an audit table, including the table name, run details, processing stage, execution status, and record count. At the end of each run, an automated **email notification** is sent with a summary of the pipeline execution. This helps the team identify failures quickly and ensures that data processing issues do not go unnoticed.

## Architecture

<img width="1344" height="670" alt="image" src="https://github.com/user-attachments/assets/084abb98-546a-42c0-b22f-cd6212ad9baf" />

## Data Sources

The project uses two types of data sources: **Neon PostgreSQL** for internal hospital records and **Azure Data Lake Storage (ADLS Gen2)** for external partner files.

### 1 Neon PostgreSQL – Internal Hospital System

The internal hospital data is stored in **Neon PostgreSQL**, a serverless PostgreSQL database used to represent the hospital network's internal system. It contains three main tables:

- **hospitals:** Stores one record for each hospital, including its name, city, state, hospital type, and bed count.
- **doctors:** Stores doctor details and links each doctor to their respective hospital using `hospital_id`.
- **patients:** Stores patient details and links each patient to their registered hospital using `registered_hospital_id` and their insurance provider using `insurance_provider_id`.

All three tables contain `created_at` and `updated_at` timestamp columns. These timestamps help track when records are created or modified. The `updated_at` column in the patients table is also used as a **watermark for incremental loading**, as patient records can change over time. Hospitals and doctors are handled using full loads.

### 2 ADLS Gen2 CSV Feeds – External Partner Files

External partner data is received as CSV files and stored in an **Azure Data Lake Storage Gen2 (ADLS Gen2)** container. It contains two main datasets:

- **lab_results:** Stores one record for each lab test, including patient, hospital, and doctor references, test name, result value, unit, result status, and reported date. Since new lab result files arrive regularly, this dataset is processed using an **append-only incremental load** instead of reloading all existing data.
- **insurance_providers:** Stores insurance provider details, including provider name, provider type, contact email, and coverage region. Since this data does not change frequently, it is processed using a **full load**.

## Source Table Schemas

The diagram below shows all five source tables, their columns, and the relationships between them through foreign keys. It includes the three tables from Neon PostgreSQL (**patients, doctors, and hospitals**) and the two external CSV datasets (**lab_results and insurance_providers**). These tables are connected through common identifiers such as patient, hospital, doctor, and insurance provider IDs, allowing data from both sources to be linked together.

<img width="1073" height="616" alt="image" src="https://github.com/user-attachments/assets/4e73119a-2ca7-4c63-8cde-4b9752866a9a" />

## Metadata-Driven Control Framework

### Why Metadata-Driven?

The project uses three tables inside the `ctrl` schema of Azure SQL Database to control the entire pipeline execution.

Instead of creating a separate pipeline for every table, all source tables, files, and Gold tables are maintained as configuration entries in a metadata table. The pipeline reads this metadata to decide what data to process, where to read it from, where to load it, and which loading strategy to use.

The `stage` column decides which pipeline should process the table:
- `SOURCE_TO_SILVER` – Handles data movement from source systems through Bronze and into Silver.
- `SILVER_TO_GOLD` – Handles transformation of Silver data into Gold tables.

The `is_active` flag allows us to enable or disable a table without making any changes to the pipeline logic.

### `ctrl.table_config`

This table stores one configuration row for every source table, external file, and Gold table. It tells the pipeline where the data comes from, where it needs to go, and how it should be loaded.

The project has **8 configured entries**: 5 for source-to-silver processing and 3 for silver-to-gold processing.

<img width="1088" height="287" alt="image" src="https://github.com/user-attachments/assets/5df14e3e-8eb7-4bc3-9421-3dd43fe78558" />

The table also contains additional configuration columns such as `source_schema_name`, `source_table_name`, `source_file_format`, `source_path`, `bronze_table_name`, `silver_table_name`, and `gold_table_name`.

For Gold-stage entries, the source and Bronze/Silver table name columns are kept NULL because Gold tables are created by combining multiple Silver tables rather than copying data from a single source table.

### `ctrl.watermark`

This table maintains the last processed watermark value for incremental loading.

Only the two incremental tables, `patients` and `lab_results`, have entries in this table because they use `MERGE` and `APPEND` loading strategies.

<img width="1086" height="206" alt="image" src="https://github.com/user-attachments/assets/a99fac69-42db-446d-a798-c6df77d94822" />


Both watermark values are initially set to `1900-01-01`. This ensures that the first pipeline run picks up the complete available history. After each successful run, the watermark is updated to the latest processed value so that the next run can continue from where the previous run stopped.

### `ctrl.audit_log`

This table keeps track of every pipeline execution. It stores one record for each table, run, and processing stage.

It captures details such as the table name, pipeline run information, processing stage, execution status, and number of records written.

<img width="1074" height="467" alt="image" src="https://github.com/user-attachments/assets/bfa624b3-bcc4-4577-bf38-64b7c228de89" />


The `status` column can have three values:

- `IN_PROGRESS` – The processing has started and is still running.
- `SUCCESS` – The processing has completed successfully.
- `FAILED` – The processing has failed.

The `records_written` column stores the record count returned by the Databricks notebook after processing the table.

This audit table is also used by the pipeline's failure-handling logic and the automated status email process to identify and report pipeline execution issues.

## Control Table Relationships

<img width="1075" height="460" alt="image" src="https://github.com/user-attachments/assets/ae6c334d-f65c-4c5b-addf-7ae201941343" />

## Pipeline Orchestration

<img width="1089" height="489" alt="image" src="https://github.com/user-attachments/assets/7d24c213-e720-4bb7-b68f-eface83030de" />

## Medallion Architecture – Data Transformation

The project follows the **Medallion Architecture (Bronze, Silver, and Gold)** in Azure Databricks to process raw data, clean and transform it, and prepare it for business reporting.

### Bronze Layer

The `Landing_to_Bronze` notebook is responsible for moving data from the Landing layer into Bronze without making any changes to the original data.

It accepts four parameters through widgets:

- `source_system`
- `table_name`
- `landing_timestamp`
- `source_file_format`

The same notebook is reused for all source tables and files.

**Handling Missing Files or No New Data**

Before reading the data, the notebook checks whether the source path exists for the given table and landing timestamp.

If the path does not exist, it means no new data has arrived for that run. Instead of throwing an error, the notebook prints a message and exits successfully using `dbutils.notebook.exit()`.

This ensures that an incremental run with no new data is treated as a successful execution rather than a failure.

**Bronze Data Loading**

When data is available, the notebook reads it based on the file format (CSV or Parquet), adds two timestamp columns:

- `landing_timestamp`
- `insert_timestamp`

The data is then appended to the corresponding Bronze table:

`adb_medisphere.bronze.<table_name>`

Bronze always maintains the raw historical data. Existing records are never overwritten or modified.

### Silver Layer

The `Bronze_to_Silver` notebook processes data from Bronze and loads it into Silver after applying the required loading strategy.

It accepts four parameters through widgets:

- `landing_timestamp`
- `table_name`
- `merge_keys`
- `load_type`

The notebook reads only the Bronze records belonging to the current `landing_timestamp`, instead of processing the entire Bronze history every time.

Based on the `load_type` configured in `ctrl.table_config`, it follows one of three loading strategies:

**1. FULL Load**

- Overwrites the entire Silver table with the current batch.
- Used for `hospitals`, `doctors`, and `insurance_providers`.
- These tables are treated as full-load tables.

**2. APPEND Load**

- Adds new records to the existing Silver table without modifying previous records.
- Used for `lab_results`.
- This is suitable because new lab test records keep arriving and existing records are not revised.

**3. MERGE Load**

- Used for the `patients` table.
- If the Silver table does not exist, the first run creates it using an overwrite.
- For subsequent runs, the notebook creates a temporary view of the incoming data and executes a dynamically generated `MERGE INTO` statement using the configured `merge_keys`.
- If a matching `patient_id` already exists, its columns are updated except `insert_timestamp`, which retains the original insertion time.
- If no matching record exists, a new record is inserted.

After processing, the notebook returns the number of records written using `dbutils.notebook.exit()`. This count is captured by Azure Data Factory and stored in the `records_written` column of `ctrl.audit_log`.

### Gold Layer

The Gold layer contains business-ready tables created by transforming and combining data from multiple Silver tables.

Three separate Databricks notebooks are used for these transformations. Each notebook is developed using an **STTM (Source-to-Target Mapping) workbook**, which defines how source data is mapped and transformed into the target tables.

The three notebooks are:

- `NB_patient_360`
- `NB_hospital_daily_summary`
- `NB_lab_test_trends`

**1. Patient 360 (`patient_360`)**

- Maintains one record per patient.
- Joins patient data with hospitals and insurance providers to get additional descriptive information.
- Aggregates lab results for each patient.
- Calculates total tests, abnormal tests, and critical tests.
- Captures the most recent lab test date.

This provides a unified view of each patient and their medical test history.

**2. Hospital Daily Summary (`hospital_daily_summary`)**

- Maintains one record per hospital per day.
- Aggregates lab results based on hospital and test date.
- Joins the calendar dimension to get additional date-related information.
- Uses the `LAG` window function to calculate day-over-day changes in test volume.

This helps track daily lab testing activity across hospitals.

**3. Lab Test Trends (`lab_test_trends`)**

- Maintains one record per test type per month.
- Aggregates lab results based on test name and month.
- Uses the calendar dimension for additional date information.
- Uses the `LAG` window function to calculate month-over-month changes in abnormal-result rates.

This helps identify trends in abnormal lab results over time.

**Gold Layer Loading Strategy**

All three Gold tables use the `FULL` loading strategy. This means they are completely rebuilt during every pipeline run using the latest available Silver data.

Similar to the Silver notebook, each Gold notebook returns the number of records written, which is captured in the audit log.


## Automated Email Notifications

The project uses **Azure Logic Apps and Azure Data Factory** to send automated email notifications after every master pipeline execution. This helps the team track pipeline status and identify failures without manually checking the audit table.

### Logic App Workflow

The `medisphere-logic-apps` Logic App contains a four-step workflow. It is triggered through an HTTP endpoint stored in the global parameter `logic_apps_url`.

<img width="627" height="788" alt="image" src="https://github.com/user-attachments/assets/f75356b9-3e1e-4f24-aebf-737f7ae36cc8" />

The workflow performs the following steps:

1. **Create HTML Table:** Converts the `status_table` JSON array received in the request body into an HTML table.
2. **Compose:** Uses a `replace()` expression to add `border="1"` to the HTML table, making it easier to read with visible gridlines in email clients.
3. **Send Email (V2):** Sends the formatted HTML content through the connected Gmail account.

### PL_SEND_EMAIL Pipeline

The `PL_SEND_EMAIL` pipeline takes `adf_run_id` as a parameter and prepares the email content before sending it to the Logic App.

<img width="1077" height="574" alt="image" src="https://github.com/user-attachments/assets/7b4c32e7-2ed3-432a-9671-cd073e3561f9" />


It uses two Lookup activities that run in parallel:

- **Read All Tables Status:** Reads the audit log records for the current pipeline run.
- **Check Overall Failed Count:** Checks how many audit log records have a status other than `SUCCESS` for the current `adf_run_id`.

Based on the failed count, the **Prepare Email Subject** activity dynamically creates the email subject in the following format:

`<ENV> | <SUCCESS or FAILED> | MEDISPHERE MASTER RUN`

The email body header and footer are prepared as fixed text. Once all the required information is available, **Prepare Logic Apps Body** combines the subject, email recipients, header, footer, and status table into a JSON request body.

Finally, a **Web activity** sends this JSON payload to the Logic App using the `logic_apps_url` endpoint.

### HTML Status Table Formatting

The JSON request sent from ADF to the Logic App contains the following fields:

- `subject` – Dynamically generated email subject.
- `email_recipients` – List of email recipients.
- `body_header` – Introductory text for the email.
- `body_footer` – Closing text for the email.
- `status_table` – Raw array of audit log records for the current run, taken directly from the Lookup output.

ADF sends the audit records as JSON without manually creating HTML markup. The Logic App handles the conversion of this JSON array into a formatted HTML table with visible borders.

**Important:** The `PL_MASTER` pipeline calls `PL_SEND_EMAIL` on completion, regardless of whether the master pipeline succeeds or fails. This ensures that an email notification is sent after every run, rather than only when a failure occurs.



