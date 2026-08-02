# Solution Architecture

This document outlines the architecture for the Veritas Claims data standardization pipeline.

## 1. Ingestion Layer

The ingestion layer is responsible for detecting and receiving raw JSON files from clinics and making them available for processing. We will use a scalable, event-driven architecture.

### High-Level Flow

1.  **File Upload:** Clinics upload their JSON medical reports to a designated folder within a Google Cloud Storage (GCS) bucket. Each clinic will have its own folder to help with organization and tracking.
2.  **Event Notification:** GCS is configured to emit an event notification whenever a new file is created in the bucket.
3.  **Message Queuing:** This notification is sent to a Google Cloud Pub/Sub topic. Pub/Sub acts as a durable and scalable message queue, which decouples the file arrival event from the actual processing logic.
4.  **Triggering Processing:** The message in the Pub/Sub queue will trigger our processing layer (e.g., a Cloud Function or Cloud Run service) to begin working on the file.

![Ingestion Flow Diagram](https://i.imgur.com/your-diagram-link.png)
_(Note: We will create and add a proper diagram later)_

### Corner Cases and Solutions

Thinking through potential failure modes is critical for a resilient system. Here's how we'll handle them:

| Corner Case                            | Problem                                                                                                                                    | Solution                                                                                                                                                                                                                                                                                                              |
| :------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Malformed JSON**                     | A file is not valid JSON, causing the parser to fail and potentially blocking the pipeline with a "poison pill" message.                   | The first processing step will be a `try/except` block to validate the JSON format. On failure, the file is immediately moved to a `dead-letter` GCS bucket, an error is logged with the file path and reason, and the message is acknowledged to remove it from the queue. This ensures fault tolerance (`NFR-3.1`). |
| **Empty or Zero-Byte Files**           | A file is uploaded with no content.                                                                                                        | The processing code will check for file size or content length. If empty, the file will be logged as a warning, archived, and processing for it will stop gracefully.                                                                                                                                                 |
| **Extremely Large Files**              | A clinic sends an abnormally large file (e.g., 500 MB), which could consume excessive memory and time, violating latency SLAs (`NFR-1.2`). | We will enforce a file size limit (e.g., 10 MB). Any file exceeding this limit will be quarantined in a separate GCS bucket for manual review, and an alert will be raised.                                                                                                                                           |
| **Duplicate File Upload**              | The same file is uploaded twice with the same name, leading to duplicate database records.                                                 | We will track processed files. Before processing, we'll check a database table (or a fast key-value store like Redis) using the unique file identifier (GCS path + generation ID). If the identifier exists, we skip the file, ensuring idempotency (`NFR-3.2`).                                                      |
| **Duplicate Content (Different Name)** | The same medical report is sent with a different filename. A file-based check will fail.                                                   | We will generate a unique "fingerprint" from the report's content itself (e.g., a hash of `patient_id` + `report_id` + `discharge_date`). This fingerprint will be used as a unique key in our target database to prevent the insertion of duplicate records.                                                         |
| **Duplicate Cloud Events**             | The cloud infrastructure guarantees "at-least-once" delivery, meaning our system might receive two notifications for a single file upload. | This is handled by the same idempotency logic for duplicate uploads and duplicate content. Our system is designed to safely process the same message multiple times with no side effects after the first successful attempt.                                                                                          |
| **Out-of-Order Events**                | Due to the distributed system, a notification for a later file might arrive before an earlier one.                                         | The pipeline will not assume chronological order based on event arrival. If the order of updates is critical for a patient, the data within the file must contain a definitive timestamp or version number. Our loading logic will use this internal timestamp to handle records correctly.                           |

## 2. Configuration Layer

To meet the "Zero-code Onboarding" requirement (`NFR-2.1`), the pipeline's logic must be controlled by external configuration files, not by code. We will use a centralized, layered configuration approach.

### Structure

The configuration will be split into two main directories: `shared` and `clinics`.

```
/config
  /shared
    /test_names.json       # Common test name mappings (e.g., "HGB" -> "Hemoglobin")
    /unit_conversions.json # Standard unit conversion rules and factors
    /reference_ranges.json # Medically accepted ranges for all standard tests
    /medicines.json        # Brand-name to generic medicine mappings
  /clinics
    /clinic_A.json         # Mappings specific to Clinic A
    /clinic_B.json         # Mappings specific to Clinic B
```

### Loading Mechanism

When a file from `clinic_A` is processed:

1.  The system first loads all configuration files from the `/shared` directory into a base configuration object.
2.  It then loads the specific `/clinics/clinic_A.json` file.
3.  The clinic-specific configuration is merged into the base configuration. Any rules defined for `clinic_A` will override the shared rules, allowing for clinic-specific exceptions while maintaining a common standard.

This approach ensures that common rules are defined only once (DRY principle), making global updates easy and scalable. Adding a new clinic only requires adding a new clinic-specific configuration file, not changing any code.

## 3. Processing Layer

The processing layer is the core of the pipeline, responsible for transforming the raw, variable JSON data into a standardized, validated, and canonical format. It is triggered by a message from the Ingestion Layer's queue and uses the rules defined in the Configuration Layer.

### Processing Pipeline Steps

The processing for each record will follow a defined sequence of steps:

1.  **Configuration Loading:** Based on the source of the file (e.g., the folder name `clinic_A`), the appropriate layered configuration is loaded as described in the Configuration Layer section.
2.  **Initial Parsing & Field Mapping:** The raw JSON data is parsed. The `field_mappings` from the clinic's configuration file are used to map the clinic's specific field names (e.g., `patient_ID`, `p_name`) to the canonical field names (e.g., `PatientID`, `PatientName`).
3.  **Data Standardization Module:** Each relevant field from the mapped record is passed through a standardization routine:
    - **Test Name Normalization (`FR-2.1`):** Uses the `test_names.json` dictionary and fuzzy matching algorithms to map variants like `Haemoglobin` or `HGB` to the canonical name `Hemoglobin`.
    - **Numeric Conversion (`FR-2.3`):** Extracts numeric values from strings (e.g., `'120.5 g/L'` -> `120.5`). It's designed to handle various formats gracefully.
    - **Unit Harmonization (`FR-2.4`):** Converts all measurements to a standard unit based on the rules in `unit_conversions.json`. For example, it would convert a Hemoglobin value from `g/L` to `g/dL` if `g/dL` is the canonical unit.
    - **Demographic & Medicine Normalization (`FR-2.5`, `FR-2.6`):** Standardizes gender, parses complex age strings ('33Y11M') into a structured format, and maps brand-name drugs to generic names using `medicines.json`.
4.  **Data Validation Module:** After standardization, the data is validated:
    - **Range Validation (`FR-3.1`):** The numeric result of each test is compared against the standard ranges defined in `reference_ranges.json`.
    - **Outlier Detection (`FR-3.2`):** Checks for physiologically implausible values that are far outside the normal range (e.g., a Hemoglobin of 999).
    - **Analytics Classification & Flagging (`FR-3.3`, `FR-3.4`):** Based on the validation steps, a dedicated analytics field for each test (`Test_Name_Analytics`) is populated with a classification: `Within Range`, `Above Range`, `Below Range`, `Outlier`, or `Invalid`.
5.  **Final Schema Generation:** The record is assembled into the final, fixed canonical schema, ensuring every record has the exact same structure (`FR-2.2`) before being sent to the Storage Layer.

## 4. Storage Layer

The storage layer is the final destination for the clean, standardized, and validated medical data. The choice of database is critical for enabling the downstream analytics and reporting that the business requires.

### Technology Choice

- **Production Database: Google BigQuery**
  We have selected BigQuery as the architectural choice for the production environment. As a serverless, highly scalable columnar data warehouse, it is purpose-built for large-scale analytics, which directly aligns with the project's goals. It allows for fast, complex queries over massive datasets, which will be essential for fraud detection, risk modeling, and regulatory reporting.

- **Prototype Database: SQLite**
  For the purposes of this assignment's prototype, a local SQLite database will be used. This removes the need for cloud infrastructure setup, is easy to include in a Git repository, and is perfectly sufficient to demonstrate the functionality of the database loader and the canonical schema. The data access code will be written using a standard library or a simple ORM to ensure that switching the database driver to BigQuery in the future would be a straightforward process.

### Schema Design

The database schema will be a direct reflection of the canonical data model defined by the processing layer (`FR-2.2`). A single, wide table will be used to store the records. Each test will have its own set of 5 columns (e.g., `Hemoglobin_Result`, `Hemoglobin_Range`, `Hemoglobin_Unit`, `Hemoglobin_Analytics`, `Hemoglobin_Name`).

This "wide table" format is highly efficient for analytics in columnar stores like BigQuery.

### Loading Strategy

- **Batch Loading:** To optimize for cost and performance with BigQuery, records will not be written one by one. The processing layer will batch standardized records (e.g., every 100 records or every 1-2 minutes) and load them into the database in a single operation.
- **Idempotency (`NFR-3.2`):** As mentioned in the Ingestion Layer, we will use a unique content-based fingerprint for each record. This will be the primary key of the database table, which prevents duplicate records from being inserted, even if the pipeline re-processes the same input file.

### Security and Credentials

Credentials for accessing the database (especially the production BigQuery instance) will **never** be hardcoded in the source code. Access will be managed securely through environment-based configuration. For local development, a Google Cloud Service Account key file will be used, referenced via the `GOOGLE_APPLICATION_CREDENTIALS` environment variable, and the key file itself will be excluded from version control via `.gitignore`.

## 5. Error Handling and Monitoring

A robust error handling strategy is crucial for a reliable pipeline (`NFR-3.1`, `FR-4.2`). Our approach is to isolate failures, ensure no data is lost, and provide visibility into pipeline health.

### Dead-Letter Strategy

We will use a "dead-letter" mechanism for any record that cannot be processed automatically. The process follows a "fail-fast" principle.

1.  **Ingestion-Time Failures (The First Check):** This is the very first step of the processing layer.
    - **Condition:** A file is received that is not a parsable JSON document, is empty, or exceeds the maximum size limit.
    - **Action:** Processing for the file is immediately stopped. The original file is moved to a dedicated "dead-letter" GCS bucket. A structured log entry is created detailing the filename and the specific reason for the failure (e.g., "Invalid JSON format"). The message is then acknowledged to prevent retries.

2.  **Processing-Time Failures:**
    - **Condition:** The file is valid JSON, but its content fails business logic during the standardization or validation steps (e.g., a critical field like `patient_id` is missing after mapping, or a key value cannot be standardized).
    - **Action:** The partially processed record, the original raw JSON, and a specific error message (e.g., "Missing mandatory field: patient_id") are written to a dedicated **`errors` table in BigQuery**. This allows the operations team to easily query, analyze, and review failed records for manual intervention or reprocessing.

### Monitoring and Alerting (`NFR-5.1`)

The pipeline must be observable to ensure it meets its SLAs.

- **Metrics:** The pipeline will emit key metrics to Google Cloud Monitoring (or an equivalent service). These will include: `files_processed_count`, `records_successful_count`, `records_failed_count`, and `processing_latency_seconds`.
- **Alerting:** We will configure alerts that automatically notify the operations team if:
  - The error rate (failed records / total records) exceeds a defined threshold (e.g., 1%).
  - The processing lag (time from file upload to DB insertion) exceeds the 15-minute SLA.
- **Logging (`NFR-5.2`):** All processing steps will emit structured logs with a unique correlation ID for each file. This allows an engineer to trace the entire journey of a single record through the pipeline, from ingestion to final storage or failure.

## 6. UI Layer

The UI layer provides the operations team with a window into the health and results of the pipeline, as required by `FR-5`. It will be a lightweight web application designed for internal use.

### Technology Stack

- **Backend:** A **Flask** (Python) web server. Flask is a lightweight and simple framework, making it ideal for creating the handful of API endpoints needed to serve the UI.
- **Frontend:** Server-side rendered HTML using the **Jinja2 templating engine** that comes with Flask. This avoids the complexity of a heavy JavaScript framework, aligning with the "lightweight UI" requirement.

### UI Components

The UI will be served as a simple web application that queries the analytics database (BigQuery in production, SQLite for the prototype) to populate its views. It will consist of several pages:

1.  **Main Dashboard (`FR-5.1`):**
    - Displays key performance indicators (KPIs) for the last 24 hours: Total files received, processed successfully, and failed.
    - Shows a count of records flagged for review (e.g., outliers).
    - Features a "Pipeline Lag" metric, showing the time difference between the last processed record and the current time, to monitor overall pipeline health.
    - Includes a "Recent Activity" feed, displaying the last ~20 log events (success or failure) to show the pipeline is active.

2.  **Flagged Records Queue (`FR-5.3`):**
    - A table displaying all records that have been flagged as "Outlier", "Above Range", or "Below Range". This allows the operations team to focus on the data that requires manual review.

3.  **Record Inspector (`FR-5.2`):**
    - A search page where an operator can look up a record by Patient ID or another unique identifier.
    - The results page will show a side-by-side view of the **original raw JSON** (for auditability, `FR-4.3`) and the final **standardized, canonical record** from the database.

4.  **Clinic Quality Summary (`FR-5.4`):**
    - A view that shows data quality metrics on a per-clinic basis, such as the duplicate rate, error rate, and missing-field rate, helping to identify problematic data sources.

**Out of Scope for UI:** Real-time, per-file progress tracking is considered out of scope for this prototype due to its complexity. The "Pipeline Lag" and "Recent Activity" metrics will be used to provide a near-real-time view of the pipeline's overall status.
