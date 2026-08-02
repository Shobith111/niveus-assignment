# Project Progress Tracker

This document tracks our progress against the assignment deliverables and requirements.

**Status Key:**

- `[ ]` - Not Started
- `[/]` - In Progress
- `[x]` - Completed

---

## 1. Core Deliverables

- `[x]` **Solution Architecture Document (`docs/SolutionArchitecture.md`)**
  - `[x]` Ingestion Layer
  - `[x]` Processing Layer
  - `[x]` Storage Layer
  - `[x]` Configuration Layer
  - `[x]` Error Handling
  - `[x]` UI Layer
  - `[/]` Addressing NFRs (Diagrams & Notes)
- `[ ]` **Working Code & UI**
  - `[ ]` Ingestion Module (Local Folder)
  - `[ ]` Standardisation Module
  - `[ ]` Validation Module
  - `[ ]` Database Loader
  - `[ ]` Operational UI
  - `[ ]` Configuration Files
  - `[ ]` Unit Tests
  - `[ ]` README.md with setup and design decisions
- `[ ]` **Assumptions Document**
  - `[ ]` Business Assumptions
  - `[ ]` Technical Assumptions
  - `[ ]` Data Assumptions
  - `[ ]` Scope Exclusions

---

## 2. Functional Requirements (FR) Checklist

### FR-1: Data Ingestion

- `[x]` FR-1.1: Multi-source Ingestion (Architected)
- `[x]` FR-1.2: Duplicate Detection (Architected)
- `[x]` FR-1.3: Schema Flexibility (Architected)

### FR-2: Data Standardisation

- `[ ]` FR-2.1: Test Name Normalisation
- `[ ]` FR-2.2: Fixed Column Schema
- `[ ]` FR-2.3: Numeric Conversion
- `[ ]` FR-2.4: Unit Harmonisation
- `[ ]` FR-2.5: Demographic Normalisation
- `[ ]` FR-2.6: Medicine Name Mapping

### FR-3: Validation & Analytics Flags

- `[ ]` FR-3.1: Range Validation
- `[ ]` FR-3.2: Outlier Detection
- `[ ]` FR-3.3: Analytics Classification
- `[ ]` FR-3.4: Incorrect Value Flagging

### FR-4: Output & Storage

- `[ ]` FR-4.1: Structured DB Load
- `[ ]` FR-4.2: Error Logging
- `[ ]` FR-4.3: Audit Trail

### FR-5: Operational UI

- `[ ]` FR-5.1: Pipeline Dashboard
- `[ ]` FR-5.2: Record Inspector
- `[ ]` FR-5.3: Flagged Records Review
- `[ ]` FR-5.4: Clinic-level Summary

---

## 3. Non-Functional Requirements (NFR) to be Addressed in Architecture

### NFR-1: Scale & Performance

- `[ ]` NFR-1.1: Throughput
- `[ ]` NFR-1.2: Latency
- `[ ]` NFR-1.3: Horizontal Scalability

### NFR-2: Clinic Onboarding

- `[ ]` NFR-2.1: Zero-code Onboarding
- `[ ]` NFR-2.2: Onboarding Time
- `[ ]` NFR-2.3: Schema Versioning

### NFR-3: Reliability & Resilience

- `[/]` NFR-3.1: Fault Tolerance
- `[/]` NFR-3.2: Idempotency
- `[ ]` NFR-3.3: Availability

### NFR-4: Data Quality & Governance

- `[ ]` NFR-4.1: Standardisation Coverage
- `[ ]` NFR-4.2: Data Lineage
- `[ ]` NFR-4.3: PII Handling

### NFR-5: Observability

- `[/]` NFR-5.1: Monitoring & Alerting
- `[ ]` NFR-5.2: Logging
