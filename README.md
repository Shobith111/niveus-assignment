# Veritas Claims - Medical Data Standardization Pipeline

This project is a complete, end-to-end data engineering pipeline designed to solve the data quality and standardization challenges faced by Veritas Claims. It ingests raw JSON medical reports from various clinics, standardizes them into a canonical schema, validates the data, and loads it into a queryable database, complete with an operational UI for monitoring.

## Architecture & Design Philosophy

The system is designed with a **cloud-native, event-driven architecture** in mind, prioritizing scalability, resilience, and maintainability.

-   **Production Architecture:** The full system architecture is designed to run on **Google Cloud Platform (GCP)**. It uses an event-driven flow where files are uploaded to a GCS bucket, triggering a Pub/Sub message that initiates a serverless processing function (e.g., Cloud Run), with the final, clean data landing in BigQuery for large-scale analytics.
-   **Prototype Implementation:** For the purpose of this demonstration, the architecture has been simulated locally. The `queue` folder acts as the ingestion point (like a GCS bucket), and the database used is **SQLite**, which is file-based and requires no external setup. This allows the core logic of the pipeline to be evaluated easily without requiring a cloud environment.

## Features Implemented

-   **Configuration-Driven ETL:** The pipeline uses a layered configuration system (`/config`) to handle clinic-specific data mappings, ensuring new clinics can be onboarded with **zero code changes**.
-   **Multi-Format Ingestion:** The system can process JSON reports with different structures (e.g., Clinic A's nested format vs. Clinic B's flatter format).
-   **Data Standardization:**
    -   Maps varied source field names to a canonical schema.
    -   Normalizes test names (e.g., "HGB", "Hemoglobin" -> "Hemoglobin").
    -   Extracts numeric values from complex strings (e.g., "14.1 g/dL" -> 14.1).
-   **Data Validation:** Lab results are validated against configurable reference ranges, with each result being classified as "Within Range", "Above Range", or "Below Range".
-   **Deduplication:** The pipeline is idempotent. It generates a unique fingerprint for each record and will not insert duplicate records into the database.
-   **Robust Error Handling:** The pipeline correctly identifies and logs errors from malformed or empty files, preventing them from halting the system.
-   **File Archival:** Successfully processed files are automatically moved from the `queue` to the `processed_data` directory, ensuring they are not processed again.
-   **Interactive Web UI:** A Flask-based web application allows users to:
    -   Upload new JSON files to the processing queue.
    -   Manually trigger a pipeline run and view the full, verbose logs in the browser.
    -   View a dashboard of successfully processed records from the live database.

---

## Setup and How to Run

### Prerequisites

-   Python 3.8+
-   `pip` for installing packages

### 1. Setup the Environment

First, create and activate a virtual environment. From the project root:

```bash
# Create the virtual environment
python -m venv .venv

# Activate the environment
# On Windows (Git Bash or equivalent)
source .venv/Scripts/activate
# On macOS/Linux
# source .venv/bin/activate
```

Then, install the required packages:

```bash
pip install -r requirements.txt
```

### 2. Prepare the Database

Run the database setup script to create a clean `veritas.db` file.

```bash
python src/database_setup.py
```

### 3. Run the Web UI

Start the Flask web server. This will make the UI available at `http://127.0.0.1:5000`.

```bash
python src/ui/app.py
```

### 4. How to Test the Pipeline

1.  **Open the UI:** In your web browser, navigate to `http://127.0.0.1:5000`.
2.  **Upload a File:** Use the **"Upload Report"** button to upload one of the sample files (e.g., `sample_data/clinic_B/report_1.json`). You will see a success message indicating the file is in the queue.
3.  **Run the Pipeline:** Navigate to the **"Run Pipeline"** page from the sidebar. Click the **"Start Pipeline Run"** button.
4.  **View the Logs:** You will be taken to a new page showing the detailed, step-by-step logs of the pipeline execution. You will see the file being ingested, processed, and loaded.
5.  **Check the Dashboard:** Navigate back to the main **"Dashboard"**. You will see the "Recent Activity" table updated with the new record you just processed.

---

## Corner Cases & Design Decisions

-   **File Size Limits:** While not hardcoded, the architecture is designed with file size in mind. The `ingest` function could easily be modified to check `os.path.getsize()` and reject files larger than a configured limit (e.g., 10 MB) to prevent memory issues.
-   **Malformed & Empty Files:** The ingestion step explicitly checks for zero-byte files and uses a `try...except` block to catch `json.JSONDecodeError`. These failures are logged to `logs/pipeline_errors.log` and the files are skipped, ensuring the pipeline is not blocked by bad data.
-   **Duplicate Content:** Handled at the database layer. A unique fingerprint is generated for each record's content, and this is used as the primary key. The `INSERT OR IGNORE` command ensures that if the pipeline is run again on the same file, a duplicate record will not be created.
-   **Variable JSON Structures:** The standardization logic uses a dot-notation path mapping system in the configuration files. This allows the pipeline to extract data from deeply nested and structurally different JSON files without needing new code for each clinic.

## Future Improvements

-   **Error Reprocessing:** A mechanism could be built for an operator to review records in the `pipeline_errors.log`, correct the source JSON file, and move it back to the `queue` to be re-processed by the pipeline.
-   **Schema Versioning:** For a production system, a schema version could be added to the configuration and the database. This would allow the pipeline to gracefully handle changes in clinic file formats over time.
-   **Enhanced Analytics:** The UI could be expanded with more advanced analytics, such as data quality scores per clinic or visualizations of lab result distributions.
-   **Asynchronous Pipeline Execution:** For very large files, the pipeline could be triggered asynchronously from the UI, allowing the user to continue browsing while the process runs in the background.
