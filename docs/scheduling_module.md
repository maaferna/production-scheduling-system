# 🕒 Scheduling Module

---

> **Confidential Project Notice:** The details documented here describe abstract workflows, algorithms, and design principles. Specific business rules and data models are not disclosed.

---

## 📖 Overview

The scheduling module is responsible for creating production programs and assigning work orders to machines and operators based on resource availability, operational constraints, and sequential process dependencies.

![Scheduling Module Overview](../static/img/production-scheduling-system1.png)

This module transforms production requirements into executable schedules by calculating task duration, locating available time slots, and reserving resources without generating conflicts.

The scheduling engine operates deterministically and persists all scheduling decisions within transactional boundaries to guarantee consistency.

---

## 🎯 Purpose

The module exists to:

- Convert production demand into scheduled execution
- Coordinate resource allocation across machines and operators
- Enforce sequential process dependencies
- Manage time-based availability
- Prevent resource conflicts
- Ensure deterministic scheduling behavior

This module represents a core operational capability of the system.

---

## 📊 Diagrams (Visual References)

A set of complementary diagrams is included here to illustrate system boundaries, data flows, and legacy integration patterns. All diagrams are intentionally abstracted to avoid disclosure of sensitive business rules or data.

1. Architecture Overview  
   ![Architecture Overview](../static/img/production-scheduling-system1.png)

2. High-level Data Flow / ETL  
   ![Data Flow - ETL](../static/img/production-scheduling-system2.png)

3. System Architecture Layer 
   ![Legacy Integration](../static/img/production-scheduling-system3.png)

4. Legacy Integration Pattern 
   ![Scheduling Sequence](../static/img/production-scheduling-system4.png)

5. Legacy Product Model Example  
   ![Scheduling Sequence](../static/img/production-scheduling-system5.png)
   > **Note for diagram 5:**  
   > The flat-file inputs shown in this diagram are representative examples of the legacy data sources. Actual production files contained additional fields and legacy-specific attributes, but only the most relevant ones are shown here to illustrate the normalization flow and target relational model.


5. Production Planning
   ![Flat-file Normalization](../static/img/production-scheduling-system6.png)


---

## 🛠️ Core Responsibilities

### 📋 Program Creation

The module initializes a production program containing a set of prioritized work orders.

**Operations:**

- Create production program
- Assign date range
- Register work order priority
- Initialize scheduling context

---

### 📅 Work Order Scheduling

Each work order is scheduled sequentially according to its defined production route.

**Operations:**

- Load production route
- Iterate process steps
- Assign resources
- Reserve time slots

---

### ⏳ Duration Calculation

Task duration is computed using production standards and pending quantities.

**Formula:**

```
required_time_hours = pending_quantity / production_standard
```

**Where:**

```
pending_quantity = quantity_requested - quantity_completed
```

The calculated duration determines the number of availability slots required.

---

### 🔗 Resource Assignment

The scheduler assigns resources required to execute each process.

**Resources:**

- Machine
- Operator

**Operations:**

- Validate resource existence
- Verify resource availability
- Reserve resource time
- Prevent overlapping assignments

---

### 📅 Availability Management

The scheduler consumes available time intervals from resource availability models.

**Entities:**

- DisponibilidadMaquina
- DisponibilidadOperador

Each availability record represents:

- start_time
- end_time
- occupied flag

---

### 📍 Slot Allocation

The scheduler locates consecutive availability intervals capable of satisfying the required duration.

**Algorithm:**

1. Retrieve available slots ordered by time
2. Evaluate slot capacity
3. Accumulate duration
4. Validate sequential continuity
5. Reserve slots

---

### ✂️ Slot Splitting

When a slot duration exceeds the required task duration, the scheduler splits the interval.

**Example:**

- Original slot: 08:00 — 16:00
- Required duration: 3 hours

**Result:**

- 08:00 — 11:00 (occupied)
- 11:00 — 16:00 (available)

This mechanism maintains accurate resource utilization.

---

### 🔄 Sequential Dependency Enforcement

Processes within a work order must follow strict execution order.

**Constraint:**

A process cannot start before the previous process generates sufficient output.

**Example:**

Cutting must complete before assembly begins.

This rule ensures production realism.

---

### 🚫 Conflict Prevention

The scheduler guarantees that:

- No machine executes two tasks simultaneously
- No operator is assigned to multiple tasks concurrently
- No overlapping intervals exist

Validation occurs before persistence.

---

### ⚛️ Transaction Management

All scheduling operations execute inside a single atomic transaction.

**Technology:**

- transaction.atomic

This ensures:

- Consistency
- Rollback safety
- Integrity

---

## 🚀 Scheduling Workflow

1. Receive scheduling request
2. Open transaction
3. Create production program
4. Load work orders
5. Sort by priority
6. Iterate work orders
7. Iterate process steps
8. Calculate required duration
9. Retrieve availability slots
10. Validate slot continuity
11. Reserve resources
12. Split availability intervals
13. Persist assignments
14. Commit transaction

---

## 📚 Core Entities

### ProductionProgram

Represents a scheduled production plan.

**Attributes:**

- id
- name
- start_date
- end_date

---

### WorkOrder

Represents a production request.

**Attributes:**

- order_code
- quantity_requested
- quantity_completed

---

### RouteStep

Represents a production process step.

**Attributes:**

- sequence
- machine
- standard_rate

---

### OperatorAssignment

Represents the association between operator and process.

**Attributes:**

- operator
- route_step
- program

---

### MachineAvailability

Represents time-based machine availability.

**Attributes:**

- start_time
- end_time
- occupied

---

### OperatorAvailability

Represents time-based operator availability.

**Attributes:**

- start_time
- end_time
- occupied

---

## 🧠 Scheduling Algorithm Type

The current implementation follows:

**Deterministic sequential scheduling**

**Characteristics:**

- Rule-based
- Constraint-driven
- Non-heuristic
- Predictable execution

This approach prioritizes reliability and operational correctness over optimization.

---

## ⛓️ Scheduling Constraints

- Sequential execution constraint
- Resource availability constraint
- Working calendar constraint
- Non-overlapping resource constraint
- Priority ordering constraint

---

## ⏰ Time Model

The scheduling engine uses a discrete interval-based time model.

**Time unit:**

- hours

**Supported concepts:**

- working hours
- calendar days
- holidays
- time zones
- shift boundaries

---

## 📈 Performance Characteristics

**Complexity:**

```
O(n × m × s)
```

**Where:**

- n = number of work orders
- m = number of process steps
- s = number of availability slots

This complexity is acceptable for medium-scale operational environments.

---

## ⚠️ Failure Scenarios

- Insufficient availability
- Missing resource definition
- Invalid production standard
- Time calculation overflow
- Slot fragmentation inconsistency

---

## 🛡️ Reliability Mechanisms

- Atomic transactions
- Input validation
- Sequential constraint enforcement
- Conflict detection
- Rollback on failure

---

## 🔍 Observability Gaps

- Limited scheduling trace visibility
- No scheduling audit log
- No performance metrics tracking
- No conflict diagnostics history

---

## ⚠️ Known Architectural Risks

- Large transactions may increase lock contention
- Concurrency conflicts may occur under parallel scheduling
- Heavy slot fragmentation may degrade performance
- Scheduling logic tightly coupled to API layer

---

## 📉 Scalability Limitations

- Single-process scheduling
- Database-bound execution
- No distributed scheduling
- Sequential algorithm design

---

## 🚧 Recommended Improvements

- Extract scheduling engine into service layer
- Introduce scheduling audit logging
- Add retry-safe idempotent scheduling
- Implement conflict detection metrics
- Support parallel scheduling execution
- Introduce heuristic optimization strategies
- Enable distributed worker-based scheduling

---

## 🔮 Future Evolution

- Heuristic scheduling
- Priority optimization
- Load balancing
- Predictive scheduling
- Simulation-based planning
- Constraint-based optimization
- Event-driven scheduling

