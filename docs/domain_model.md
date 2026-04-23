# 🏗️ Domain Model

---

## 📖 Overview

The system models operational data from a manufacturing environment, integrating legacy records into structured relational entities.

The domain focuses on:

- Production operations
- Technical specifications
- Resource management
- Scheduling
- Reporting

---

## 🧩 Core Entities

### 🏷️ Product

Represents a manufactured item.

**Attributes:**

- Code
- Description
- Family
- Subfamily
- Unit of measure

---

### 🔩 Component

Represents a physical element used in production.

**Relationships:**

- Belongs to product
- May be reused across products

---

### 🛠️ Work Order

Represents a production request.

**Attributes:**

- Order code
- Status
- Quantity requested
- Quantity completed

---

### 📑 Technical Specification

Defines how a product is manufactured.

**Relationships:**

- Linked to product
- Linked to components
- Defines production steps

---

### ⚙️ Machine

Represents production equipment.

**Attributes:**

- Machine code
- Description
- Operational capacity

---

### 👤 Operator

Represents a human resource.

**Attributes:**

- Name
- Skill
- Availability

---

### ⏰ Availability

Represents time-based resource availability.

**Types:**

- DisponibilidadMaquina
- DisponibilidadOperador

**Attributes:**

- Start time
- End time
- Occupied

---

### 📅 Production Program

Represents a scheduled production plan.

**Relationships:**

- Contains work orders
- Assigns machines
- Assigns operators

---

## 🔗 Relationship Summary

- Product → Technical Specification
- Technical Specification → Work Order
- Work Order → Machine
- Work Order → Operator
- Machine → Availability
- Operator → Availability
