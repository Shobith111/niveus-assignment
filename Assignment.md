## Medical Data Standardisation

## 1. Business Case - Veritas Claims

## 1.1 About Veritas Claims Analytics

Veritas Claims is a health insurance claims processing company that sits at the intersection of healthcare providers and insurance payors. Every day, the company ingests and adjudicates over 200,000 medical reports submitted by a nationwide network of clinics, hospitals, and diagnostic labs — each operating on their own systems with their own data conventions.

## 1.2 The Problem

When a patient is discharged or undergoes a diagnostic test, the clinic generates a medical report and transmits it as a JSON file to Veritas Claim's ingestion layer. On paper, this is straightforward. In practice, it is a data quality nightmare.

## What Veritas Claims Receives Every Day

200,000+ JSON files from 500+ clinics across the country

Each clinic uses its own field names, units, date formats, and test naming conventions Duplicate reports — the same patient's discharge summary submitted twice from different systems Mixed data types — a result field may contain '120000 cells/cu.mm' or just '120000' or 'NEGATIVE'

Brand-name medications that need to be resolved to their generic equivalents for analysis

The downstream consequences are severe:

- Claims analysts cannot compare lab values across clinics because 'Haemoglobin' and 'Hemoglobin' are treated as different tests

- Automated adjudication rules fail on non-numeric result fields

- Outlier lab values slip through undetected, causing incorrect claim approvals

- Regulatory reporting is inconsistent because age, gender, and date fields are not standardised

## 1.3 The Opportunity

Veritas Claims needs a scalable, intelligent data pipeline that can ingest raw JSON medical reports from any clinic, standardise them into a clean canonical schema, validate results against medically accepted reference ranges, and load the structured data into an analytics database — all with zero manual intervention.

The pipeline must be designed to handle today's 200k daily volume and scale to accommodate new clinic onboarding without code changes. It must also provide a lightweight UI for operations teams to monitor pipeline health, inspect flagged records, and review outliers.


## Why This Matters

Faster claim adjudication → improved cash flow and customer satisfaction Consistent data → accurate fraud detection and risk modelling Scalable onboarding → more clinics processed without growing the ops team Regulatory confidence → clean, auditable records for compliance reporting

## 2. Requirements

## 2.1 Functional Requirements - to be implemented in code

## FR-1: Data Ingestion

| Requirement | Description | Required/ |
| --- | --- | --- |
|   |   | Optional |
| FR-1.1 Multi-source | Read JSON files from a GCS bucket (or equivalent cloud object | Required |
| Ingestion | store). Support batch ingestion triggered on file arrival or on a |   |
|   | schedule. |   |
| FR-1.2 Duplicate | Identify and suppress duplicate records — e.g., the same | Required |
| Detection | patient discharge summary submitted more than once. |   |
|   | Deduplication logic must be configurable. |   |
| FR-1.3 Schema | Accept JSON files with varying field names and structures | Required |
| Flexibility | across different clinics without requiring schema changes in the |   |
|   | pipeline. |   |

## FR-2: Data Standardisation

| Requirement | Description | Required/ |
| --- | --- | --- |
|   |   | Optional |
| FR-2.1 Test Name | Map non-standard, misspelled, or variant test names to a | Required |
| Normalisation | canonical name. Example: Haemoglobin / Hemoglobin / |   |
|   | aemoglobin → Hemoglobin. Use a configurable |   |
|   | lookup/fuzzy-match dictionary |   |
| FR-2.2 Fixed | For each defined test, produce exactly 5 columns: Test_Name, | Required |
| Column Schema | Test_Name_Result, Test_Name_Range, Test_Name_Unit, |   |
|   | Test_Name_Analytics. If a test is absent from a report, leave the |   |
|   | columns blank. |   |
| FR-2.3 Numeric | Convert result fields to numeric values wherever applicable. | Required |
| Conversion | Example: '120000 cells/cu.mm' → 120000. Handle mixed |   |
|   | text+numeric, combined multi-value strings, and null/missing |   |
|   | values gracefully |   |


| FR-2.4 Unit | Standardise units for the same test across different clinics. | Required |
| --- | --- | --- |
| Harmonisation | Example: mil/cu.mm vs mil/cu.cm must resolve to a canonical |   |
|   | unit with appropriate value conversion. |   |
| FR-2.5 | Standardize age (e.g. '33Y11M265D' → structured age), gender | Optional |
| Demographic | (M / Male → canonical form), and date fields (multiple formats |   |
| Normalisation | → ISO 8601). |   |
| FR-2.6 Medicine | Map brand-name medications to their generic equivalents using | Optional |
| Name Mapping | a maintained reference dictionary. |   |

## FR-3: Validation & Analytics Flags

| Requirement | Description | Required/ |
| --- | --- | --- |
|   |   | Optional |
| FR-3.1 Range | Validate each numeric test result against medically accepted | Required |
| Validation | reference ranges. Flag values that are outside the range. |   |
| FR-3.2 Outlier | Identify and flag extreme or physiologically implausible values | Required |
| Detection | (e.g. haemoglobin of 0.1 or 999) as outliers, separate from |   |
|   | 'above/below range'. |   |
| FR-3.3 Analytics | Populate Test_Name_Analytics with one of: Within Range, | Optional |
| Classification | Above Range, Below Range, Outlier, or Invalid for each test |   |
|   | result. |   |
| FR-3.4 Incorrect | Flag results that are non-numeric where numeric is expected, or | Optional |
| Value Flagging | that contain contradictory data (e.g. a combined field with |   |
|   | conflicting values). |   |

## FR-4: Output & Storage

| Requirement | Description | Required/ |
| --- | --- | --- |
|   |   | Optional |
| FR-4.1 Structured | Load the standardised, validated records into a relational or | Required |
| DB Load | columnar database (e.g. BigQuery, PostgreSQL) in the |   |
|   | canonical schema |   |
| FR-4.2 Error | Records that fail processing must be written to an error log / | Optional |
| Logging | dead-letter store with the reason for failure, for manual review |   |
|   | or reprocessing |   |
| FR-4.3 Audit Trail | Retain the original raw JSON alongside the transformed record | Optional |
|   | so that any standardisation decision can be audited |   |

## FR-5: Operational UI

| Requirement | Description | Required/ |
| --- | --- | --- |
|   |   | Optional |
| FR-5.1 Pipeline | A lightweight web UI showing daily ingestion stats: total files | Required |
| Dashboard | received, processed, failed, and flagged |   |


| FR-5.2 Record | Ability to search and view individual patient records — raw | Optional |
| --- | --- | --- |
| Inspector | JSON alongside the standardised output. |   |
| FR-5.3 Flagged | A queue of records with validation flags (outliers, out-of-range, | Optional |
| Records Review | errors) for ops team review. |   |
| FR-5.4 Clinic-level | Per-clinic data quality metrics: duplicate rate, error rate, | Optional |
| Summary | missing-field rate. |   |

## 2.2 Non-Functional Requirements - to be explained via diagrams and tech/concept notes and references describing the tools, technology and approach to be used

## NFR-1: Scale & Performance

| Requirement | Description | Required/ |
| --- | --- | --- |
|   |   | Optional |
| NFR-1.1 Throughput Process 200,000 JSON files per day at steady state. Must |   | Required |
|   | handle burst volumes of up to 2x (400k/day) without pipeline |   |
|   | failure - optional for assignment/instead explain in the |   |
|   | architecture or during interview |   |
| NFR-1.2 Latency | End-to-end latency from file landing in GCS to record available | Required |
|   | in the database must not exceed 15 minutes for 95th percentile |   |
|   | of records - optional for assignment/instead explain in the |   |
|   | architecture or during interview |   |
| NFR-1.3 Horizontal | Processing components must scale horizontally. Adding new | Optional |
| Scalability | workers should linearly increase throughput without |   |
|   | architectural changes - optional for assignment/instead explain |   |
|   | in the architecture or during interview |   |

## NFR-2: Clinic Onboarding

| Requirement | Description | Required/ |
| --- | --- | --- |
|   |   | Optional |
| NFR-2.1 Zero-code | Adding a new clinic must not require code changes. All | Required |
| Onboarding | clinic-specific field mappings, unit conversions, and naming |   |
|   | conventions must be configurable via metadata / config files - |   |
|   | required for assignment |   |
| NFR-2.2 | A new clinic with a documented JSON schema must be | Required |
| Onboarding Time | onboardable within 1 business day - optional for |   |
|   | assignment/instead explain in the architecture or during |   |
|   | interview |   |
| NFR-2.3 Schema | Support multiple versions of the same clinic's schema if the | Optional |
| Versioning | clinic changes its format over time - optional for |   |
|   | assignment/instead explain in the architecture or during |   |
|   | interview |   |


*NFR-3: Reliability & Resilience*

| Requirement | Description | Required/ |
| --- | --- | --- |
|   |   | Optional |
| NFR-3.1 Fault | A failure in processing one file must not block processing of | Required |
| Tolerance | other files. Failed records go to a dead-letter queue - |   |
| NFR-3.2 | Re-running the pipeline on the same input files must produce | Required |
| Idempotency | the same output — no duplicate records in the database. |   |
| NFR-3.3 Availability The pipeline must maintain 99.5% uptime. Planned |   | Optional |
|   | maintenance windows must not exceed 2 hours per month. |   |

*NFR-4: Data Quality & Governance*

| Requirement | Description | Required/ |
| --- | --- | --- |
|   |   | Optional |
| NFR-4.1 | At least 98% of test name variants in incoming data must be | Required |
| Standardisation | resolved to canonical names within 30 days of a new clinic |   |
| Coverage | going live. |   |
| NFR-4.2 Data | Every output record must be traceable to its source file, clinic, | Required |
| Lineage | and ingestion timestamp. |   |
| NFR-4.3 PII | Patient identifiers must be handled in compliance with | Optional |
| Handling | applicable data privacy regulations. Masking or tokenisation of |   |
|   | PII fields must be supported. |   |

*NFR-5: Observability*

| Requirement | Description | Required/ |
| --- | --- | --- |
|   |   | Optional |
| NFR-5.1 Monitoring | Key pipeline metrics (throughput, error rate, lag) must be | Required |
| & Alerting | exposed to a monitoring system. Alerts fire when error rate |   |
|   | exceeds 1% or processing lag exceeds SLA. |   |
| NFR-5.2 Logging | All processing steps must emit structured logs with correlation | Required |
|   | IDs so a single record's journey can be traced end-to-end. |   |


## 3. Deliverables

Your submission must include the following three artefacts. Evaluation is equally weighted across solution thinking, code quality, and communication clarity.

## 3.1 Solution Architecture (Mid-Level clarity)

Produce a solution architecture diagram and an accompanying narrative (max 2 pages) covering the following:

## Architecture Must Address the Functional Requirements (FR1-5):

- Ingestion layer — how JSON files land from clinics into GCS (or equivalent)

- Processing layer — how files are picked up, parsed, standardised, validated

- Storage layer — database choice and schema design for the canonical output

- Configuration layer — how clinic-specific mappings are stored and applied without code changes

- Error handling — dead-letter queue, alerting, and reprocessing strategy

- UI layer — how the operational dashboard is served

## Additional diagrams, tech/conceptual notes Addressing the Non-Functional Requirements (NFR1-5):

- Scale & Performance

- Clinic Onboarding

- Reliability & Resilience

- Data Quality & Governance

- Observability

## Assumptions to State Explicitly:

- Source: JSON files arrive in a GCS bucket, organised by clinic ID and date

- Database: Parsed, standardised records are loaded into a relational or columnar DB of your choice

- You may use managed cloud services (Data Engineering/Python Runners - Cloud Run/Dataflow, NLP Algorithms, GenAI/Gemini, BigQuery, etc.) or open-source equivalents

- State any additional assumptions clearly in a section labelled 'Assumptions'

## What We Are Evaluating

Can you identify the right architectural patterns for this problem (streaming vs batch, schema-on-read vs schema-on-write)?

Have you thought through the failure modes — what happens when a clinic sends a malformed file? Is your design genuinely extensible, or would adding a new clinic require developer intervention? Do you understand the trade-offs you are making (cost, latency, complexity)?


## 3.2 Working Code with UI

Implement a working end-to-end prototype of the pipeline. The scope is scoped for a take-home exercise — use sample JSON files (provided in the assignment folder) as your input.

## Code Deliverables:

| Deliverable | Description | Evaluation Criteria |
| --- | --- | --- |
| Ingestion Module | Reads JSON files from a local folder | Handles malformed JSON |
|   | (simulating GCS). Handles file discovery, | gracefully; logs errors with |
|   | basic validation, and passes records | context |
|   | downstream. |   |
| Standardisation | Implements FR-2.1 through FR-2.6: test | All 6 FR-2.x requirements |
| Module | name normalisation, numeric conversion, | demonstrably addressed on |
|   | unit harmonisation, demographic | sample data |
|   | normalisation, and medicine mapping. |   |
| Validation Module | Implements FR-3.1 through FR-3.4: range | Test_Name_Analytics populated |
|   | checks, outlier detection, analytics | correctly across a range of test |
|   | classification. | cases |
| Database Loader | Loads standardised records into a local | Idempotent — re-running does |
|   | SQLite or PostgreSQL database (or | not create duplicate rows |
|   | BigQuery if preferred). Schema matches |   |
|   | canonical column spec. |   |
| Operational UI | A lightweight web interface (any | UI is functional; does not need to |
|   | framework) showing: pipeline run | be production-grade but must be |
|   | summary, flagged records queue, | usable |
|   | clinic-level quality stats, and record |   |
|   | inspector. |   |
| Configuration Files | Clinic mapping configs, test name | Adding a new test or clinic |
|   | dictionaries, reference ranges, and | variant requires only a config |
|   | medicine name mappings as editable files | change, not code |
|   | (JSON/YAML). |   |

## Code Quality Standards:

- Modular, well-commented code — another engineer should be able to understand and extend it

- README with: setup instructions, architecture summary, key design decisions, known limitations

- Unit tests for at least the standardisation and validation modules

- A sample input folder with at least 5 varied JSON files demonstrating different clinic formats


## 3.3 Assumptions Document

Include a structured assumptions document alongside your submission. This is not an afterthought — it is a core part of the evaluation. We want to see how you reason under ambiguity.

## Structure Your Assumptions As:

- Business Assumptions — what you assumed about the business context, volume, or process that is not stated explicitly

- Technical Assumptions — infrastructure, database, framework, and tooling choices and why

- Data Assumptions — how you handled edge cases in the sample data; what you would need to know before going to production

- Scope Exclusions — what you consciously left out and why, and what it would take to include it

## Evaluation Note on Assumptions

A candidate who states clear, well-reasoned assumptions scores higher than one who makes the same assumptions silently.

We are not looking for perfection — we are looking for engineering judgment and business awareness.

If you made a simplification to save time, say so, and describe what the production version would look like.


## 4. Evaluation Rubric

Submissions will be evaluated by a panel of senior engineers and a domain lead. The following rubric is provided in the interest of transparency.

| Dimension | What We Look For | Weight |
| --- | --- | --- |
| Business | Does the README and assumptions doc show you understand the | 20% |
| Contextualisation | real-world problem, not just the technical task? |   |
| Solution Architecture Is the design sound, extensible, and appropriately scoped? Are |   | 25% |
|   | trade-offs articulated? |   |
| Code Quality | Is the code modular, readable, and tested? Would a teammate be | 25% |
|   | able to extend it? |   |
| Functional | Do all FR-1 to FR-5 requirements have working implementations in | 20% |
| Completeness | the prototype? |   |
| Communication | Is documentation clear, concise, and professional? Could a | 10% |
| Clarity | non-technical stakeholder understand the solution? |   |

## 5. Submission Guidelines

- Submit a single GitHub repository (public or private with access granted to the review panel)

- Repository must include: /src (code), /config (mapping files), /sample-data (input JSONs), /docs (architecture diagram + assumptions doc), README.md [URL 🔗](http://readme.md)

- Recommend diagrams to be drawn using Draw.io and its extract presented in Google Slides align with tech/conceptual notes, architecture description, references, etc. [URL 🔗](http://draw.io)

- Time allocation: This assignment is designed for 12–24 hours of focused work. Scope your effort accordingly — a well-reasoned, partially complete solution outscores an overbuilt one with no documentation.

- Deadline: 48 hours from receipt of this document

## A Note to Candidates

This assignment is designed to surface engineers who think in systems, not just in code.

The best submissions we have seen are not the most complex ones — they are the ones where we can see the candidate understood the business problem, made deliberate trade-offs, and explained their thinking clearly.

We are hiring engineers who will work alongside domain experts, analysts, and product managers. Your ability to communicate across technical and business audiences is as important as your code. Good luck.
