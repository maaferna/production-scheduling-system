# 🔄 System Flow

---

## 📖 Overview

The system synchronizes operational data from a legacy COBOL environment into a modern relational backend.
It supports batch data ingestion, asynchronous processing, reporting, and operational workflows such as production planning.

---

## 🛠️ Step 1 — Legacy Data Generation

The legacy system generates operational data using batch processes.

**Technology:**

- COBOL
- Indexed files
- Scheduled batch execution

**Output:**

- CSV files
- TXT files
- Indexed data exports

These files are placed in shared network directories accessible to the backend system.

---

## 📂 Step 2 — Data Detection and Import Trigger

The backend detects available files through:

**Methods:**

- Scheduled tasks
- Manual triggers
- API endpoints

**Trigger examples:**

- Scheduled batch execution
- Manual user action
- Background synchronization job

---

## 📥 Step 3 — Data Ingestion

The system reads external files and parses structured records.

**Operations:**

- Open file
- Detect encoding
- Split records by delimiter
- Validate data format
- Normalize field values

**Typical tools:**

- csv
- chardet
- Custom parsing utilities

---

## 🔄 Step 4 — Data Transformation

Legacy records are converted into relational domain entities.

**Operations:**

- Map legacy fields to models
- Resolve relationships
- Validate foreign keys
- Apply business rules
- Prevent duplicates

**Typical methods:**

- get_or_create
- update_or_create
- transaction.atomic

---

## 💾 Step 5 — Data Persistence

Validated data is stored in the relational database.

**Entities may include:**

- Products
- Components
- Work orders
- Production records
- Technical specifications
- Operational metrics

All operations occur within atomic transactions.

---

## ⏳ Step 6 — Asynchronous Processing

Background workers execute long-running tasks.

**Examples:**

- Batch imports
- Daily calculations
- Data synchronization
- Metric generation

**Technology:**

- Celery
- Redis or RabbitMQ

---

## 📊 Step 7 — Reporting and Operational Access

Users interact with the system through API endpoints and UI dashboards.

**Capabilities:**

- Query production data
- Generate reports
- Analyze performance
- Manage operational workflows
- Create production programs

---

## 📅 Step 8 — Optional Scheduling Workflow

When required, the system performs production planning.

**Operations:**

- Create production program
- Assign machines and operators
- Calculate task duration
- Allocate time slots
- Persist scheduling decisions

This workflow depends on synchronized operational data.

---

## 🎯 Result

Operational data becomes:

- Centralized
- Consistent
- Traceable
- Accessible for reporting and planning
