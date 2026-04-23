# 🏛️ System Architecture

---

> **Confidential Project Notice:** The details documented here focus on abstract architectures, patterns, and concepts. Specific business logic and proprietary implementations are not disclosed.

---

## 🏗️ Architecture Style

The system follows a **modular monolithic architecture** designed to integrate legacy data sources with modern operational workflows.

All components are deployed within a single backend application but organized into functional modules responsible for data ingestion, transformation, persistence, reporting, and operational management.

The architecture enables gradual modernization of legacy systems while maintaining operational continuity.

---

## 🧩 High-Level Components

### 📂 Legacy Data Source

External system responsible for generating operational data.

**Technology:**

- COBOL-based applications using indexed files and batch execution

**Responsibilities:**

- Generate operational data exports
- Maintain legacy transactional processes
- Produce flat files for synchronization
- Support scheduled batch execution

---

### 📥 Data Ingestion Layer

Responsible for importing data exported from the legacy system into the modern backend.

**Responsibilities:**

- Locate and read external files
- Parse and validate data
- Transform and normalize records
- Persist data into the relational database

**Typical inputs:**

- CSV files
- TXT files
- legacy batch exports

---

### 🔄 Data Transformation and Synchronization Layer

Core integration logic that converts legacy records into relational domain entities.

**Responsibilities:**

- Map legacy structures to domain models
- Resolve relationships between entities
- Enforce referential integrity
- Create or update records
- Maintain data consistency
- Prevent duplication

**Typical operations:**

- get_or_create
- update_or_create
- transaction management
- data normalization

---

### ⏳ Asynchronous Processing Layer

Handles long-running and resource-intensive operations outside the main request cycle.

**Responsibilities:**

- Execute batch import processes
- Calculate operational metrics
- Synchronize large datasets
- Retry failed operations
- Schedule recurring tasks

**Typical technologies:**

- Celery
- Message broker (Redis or RabbitMQ)

---

### 🌐 API Layer

Provides controlled access to the system through REST endpoints.

**Responsibilities:**

- Validate incoming requests
- Orchestrate business workflows
- Manage transactions
- Expose CRUD operations
- Return serialized responses
- Enforce authentication and permissions

**Typical operations:**

- Create records
- Update operational data
- Trigger batch processing
- Retrieve reporting data

---

### 📊 Reporting and Analytics Module

Provides operational visibility based on synchronized data.

**Responsibilities:**

- Generate production reports
- Compute operational metrics
- Expose aggregated data
- Support historical analysis
- Enable decision-making workflows

**Typical outputs:**

- Production summaries
- Delay metrics
- Operational indicators
- Historical performance data

---

### 🛠️ Production Planning and Scheduling Module

Subsystem responsible for assigning work orders to resources and managing execution timelines.

**Responsibilities:**

- Create production programs
- Assign machines and operators
- Calculate task duration
- Manage time-slot availability
- Enforce sequential process constraints
- Prevent resource conflicts

**Important:**

This module operates on synchronized data produced by the integration layer.

It is not the primary system function but a downstream operational capability.

---

### 📅 Availability Management Module

Manages time-based resource availability.

**Entities:**

- DisponibilidadMaquina
- DisponibilidadOperador

**Responsibilities:**

- Generate base availability
- Update occupied intervals
- Split time slots dynamically
- Maintain temporal consistency

---

### 🗄️ Database

Relational persistence layer responsible for storing operational data.

**Technology:**

- PostgreSQL

**Responsibilities:**

- Store synchronized legacy data
- Maintain relationships between entities
- Ensure data integrity
- Support transactional operations
- Enable reporting and analytics

---

## 🔗 Component Interaction

Legacy System
→ Data Export
→ Data Ingestion
→ Data Transformation
→ Database
→ API Layer
→ Operational Modules
→ Reporting / Scheduling

---

## 🚀 Core Data Flow

Legacy File Export
→ Import Process
→ Data Transformation
→ Relational Persistence
→ API Access
→ Reporting and Planning

---

## ⏲️ Transaction Boundaries

Critical operations are executed inside atomic transactions.

**Examples:**

- Batch data imports
- Entity synchronization
- Production program creation
- Resource assignment

This guarantees:

- Consistency
- Rollback safety
- Data integrity

---

## ⚙️ Processing Model

The system combines synchronous and asynchronous execution models.

### Synchronous Operations

- CRUD operations
- User-driven workflows
- Configuration updates

### Asynchronous Operations

- Batch imports
- Scheduled calculations
- Large data synchronization
- Background processing

---

## ☁️ Deployment Model

Single backend service
Single relational database
Optional background worker service
Single frontend application

**Typical deployment components:**

- Backend API
- Database
- Worker process
- Message broker

---

## 📏 Architectural Characteristics

- Monolithic deployment
- Modular internal design
- Legacy system integration
- Batch processing workflows
- Relational persistence
- Asynchronous task execution
- Operational reporting support
- Incremental modernization capability

---

## 💪 Architectural Strengths

- Controlled integration with legacy systems
- Strong data consistency through transactions
- Modular domain structure
- Support for asynchronous processing
- Extensible operational workflows
- Centralized relational persistence

---

## ⚠️ Architectural Risks

- Tight coupling between integration logic and persistence layer
- Performance bottlenecks during large batch imports
- Concurrency risks in scheduling operations
- Limited horizontal scalability in monolithic deployment
- Dependency on external file-based data sources
- Operational fragility if legacy exports fail

---

## 📈 Architectural Evolution Path

Future improvements may include:

- Event-driven ingestion
- Service-oriented decomposition
- Distributed task execution
- Improved observability
- Streaming-based synchronization
- Dedicated scheduling service
