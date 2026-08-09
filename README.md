# 🚀 Legacy Data Integration and Operations Management System

---

## 🛠️ Technology Stack

<p>
<img src="https://img.shields.io/badge/Python-3.9%2B-blue" />
<img src="https://img.shields.io/badge/Django-3.2%2B-green" />
<img src="https://img.shields.io/badge/PostgreSQL-Relational_DB-blue" />
<img src="https://img.shields.io/badge/Vue.js-Frontend-4FC08D" />
<img src="https://img.shields.io/badge/Vuex-State_Management-35495E" />
<img src="https://img.shields.io/badge/Celery-Task_Queue-yellow" />
<img src="https://img.shields.io/badge/Redis-Cache%2FQueue-red" />
<img src="https://img.shields.io/badge/RabbitMQ-Message_Broker-FF6600" />
<img src="https://img.shields.io/badge/COBOL-Legacy-grey" />
<img src="https://img.shields.io/badge/REST-API-005571" />
</p>

<details>
<summary><strong>Click to expand full technology stack inventory</strong></summary>

### Programming Languages

| Language   | Role in the System                                      |
|------------|--------------------------------------------------------|
| Python     | Backend logic, scheduling engine, data processing      |
| JavaScript | Frontend interaction and state management              |
| SQL        | Relational persistence and database operations         |
| COBOL      | Legacy batch processing and file-based data generation |
| HTML/CSS   | User interface rendering                               |

---

### Backend Frameworks

| Framework               | Responsibilities                                                                 |
|-------------------------|---------------------------------------------------------------------------------|
| Django                 | API endpoints, business logic, ORM persistence, authentication, transaction management, domain modeling |
| Django REST Framework  | API serialization, request validation, authentication, response formatting, nested data handling |
| Celery                 | Asynchronous background processing, batch imports, scheduled calculations, data synchronization, retry logic, long-running tasks |

---

### Frontend Frameworks

| Framework | Responsibilities                                                                 |
|-----------|---------------------------------------------------------------------------------|
| Vue.js    | Interactive UI, production planning interface, drag-and-drop ordering, form management, state rendering |
| Vuex      | State management, UI synchronization, data persistence in memory               |

---

### Database

| Database   | Responsibilities                                                                 |
|------------|---------------------------------------------------------------------------------|
| PostgreSQL | Primary persistence layer for production programs, work orders, resource availability, assignments, scheduling results |

---

### Message Broker

| Broker     | Responsibilities                                                                 |
|------------|---------------------------------------------------------------------------------|
| Redis      | Task queue management, message delivery, background job coordination, retry handling |
| RabbitMQ   | Task queue management, message delivery, background job coordination, retry handling |

---

### Task Scheduling

| Tool               | Responsibilities                                                                 |
|--------------------|---------------------------------------------------------------------------------|
| Celery Beat        | Periodic job execution, daily calculations, batch processing, system automation |
| Windows Task Scheduler | Periodic job execution, daily calculations, batch processing, system automation |

---

### UI Libraries

| Library    | Responsibilities                                                                 |
|------------|---------------------------------------------------------------------------------|
| SortableJS | Drag-and-drop ordering, priority management, UI interaction                     |
| Bootstrap  | Responsive design, UI components                                                |

</details>

---

> **Notice:** This project was developed for a private company. All code, implementation details, and company-specific information are confidential and not included in this repository. This documentation provides an abstract overview of the system's architecture, engineering concepts, and design principles for portfolio and review purposes only. The architecture and data model shown here are generalized, and all sample records are illustrative — no client data is reproduced.

---

## 📂 Abstract Directory Structure

```text
production-scheduling-system/
├── README.md
├── LICENSE
├── ... (confidential source code and modules)
```

---

## 📖 Overview

This project documents the design and implementation of a production data integration platform that modernizes a legacy COBOL-based system by synchronizing operational data into a relational backend.

The system automates the ingestion of flat files generated by legacy programs, transforms them into structured domain entities, and persists them into a modern database to support reporting, operational workflows, and downstream planning processes.

It combines batch data processing, asynchronous task execution, relational data modeling, and API-driven business operations within a modular backend architecture.

---

## 🛑 Problem

The organization relied on a legacy COBOL system that stored operational data in indexed files and exported information through flat-file processes.

This architecture created several limitations:

* Fragmented data storage
* Lack of centralized reporting
* Manual synchronization processes
* Limited traceability
* Operational delays
* Difficulty integrating modern applications

A reliable mechanism was required to bridge the legacy system and a modern relational platform without disrupting existing operations.

---

## ✅ Solution

This system implements a controlled data integration pipeline that:

* Imports legacy data from file-based exports
* Transforms structured records into relational entities
* Maintains referential integrity across domain models
* Executes batch processing tasks asynchronously
* Supports CRUD operations for operational workflows
* Generates reporting data from synchronized records
* Enables future migration away from legacy persistence

---

## 🌟 Core Capabilities

* Legacy system integration via flat-file ingestion
* Batch data import and transformation pipelines
* Relational data synchronization
* Asynchronous task execution
* Transaction-safe persistence
* Reporting and operational dashboards

---

## 📊 Architectural Diagrams and Context

For deeper insight into the system's design, refer to the detailed abstraction documentation inside `docs/`:

* `docs/architecture.md`: Overall modular monolith architecture
* `docs/scheduling_module.md`: Time-based resource scheduling algorithms
* `docs/async_processing.md`: Event and background task execution
* `docs/data_ingestion_pipeline.md`: Batch ETL processing from legacy systems
* `docs/domain_model.md`: Domain-driven relational design
* `docs/system_flow.md`: Request lifecycle and data flow
* `docs/reporting_system.md`: Data aggregation and analytics
* `docs/risk_and_improvements.md`: Challenges and future directions

These documents focus strictly on patterns, structures, and concepts, omitting proprietary code or logic.

---

## Contributing

This repository is for documentation and portfolio purposes only. Contributions are not accepted as the implementation is proprietary and confidential.

---

## License

This project is licensed under the [MIT License](LICENSE).

---


## Contact

For inquiries about the system's architecture or engineering approach, please contact the maintainer via GitHub.

---

---

## Technologies

* Python
* Django
* Django REST Framework
* PostgreSQL
* Celery
* Redis / RabbitMQ
* CSV / file-based ingestion
* Transaction management
* Timezone handling

Legacy environment:

* COBOL
* Indexed file storage
* Batch execution
* File-based data export

---

## Key Engineering Concepts

* Legacy system integration
* Batch data processing
* Data normalization
* Referential integrity management
* Asynchronous task orchestration
* Transaction-safe persistence
* Domain-driven modeling
* Incremental schema migration

---

## System Modules

Core system:

* Legacy data import engine
* Data transformation and validation layer
* Relational persistence
* Reporting and operational data services

Secondary modules:

* Production scheduling engine
* Resource availability management
* Operational metrics calculation

---

## Future Improvements

* Streaming-based ingestion instead of batch processing
* Event-driven architecture
* Distributed task execution
* Observability and monitoring
* Incremental data synchronization
* Dedicated scheduling service

---

## Status

Production-ready integration platform supporting legacy system interoperability and modern operational workflows.
