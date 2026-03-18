🌊 Production Incident Tracker – Data Model (MVP)
📌 Overview

The data model supports the core functionality of the PIT MVP:

Predefined roles and incident categories

Capturing production incidents

Tracking status, priority, assignment, and resolution time

Minimalist MVP – no database, all data in memory

The design separates:

Domain models (business logic)

API DTOs (REST responses)

External DTOs (for future ERP/monitoring integration)

📍 Incident (Domain Model)

Represents a production incident in the system.

Field	Type	Constraints	Description
id	UUID	not null	Unique incident identifier
title	String	not null	Short incident description
description	String	nullable	Detailed incident description
priority	Priority	not null	LOW / MEDIUM / HIGH
status	Status	not null	OPEN / IN_PROGRESS / RESOLVED
createdAt	LocalDateTime	not null	Incident creation timestamp
updatedAt	LocalDateTime	not null	Last update timestamp
resolvedAt	LocalDateTime	nullable	Resolution timestamp
assignedTo	String	nullable	Name of the user assigned
rootCause	RootCause	nullable	Incident root cause information
📍 Embedded Configuration (MVP)

Roles: Operator, Manager
Priorities: LOW, MEDIUM, HIGH
Statuses: OPEN, IN_PROGRESS, RESOLVED
Root Cause Categories: Machine, Material, Human

These are stored in memory as:

Static enums

Or a dedicated in-memory repository class

📍 RootCause (Domain Model)

Represents the root cause of an incident.

Field	Type	Constraints	Description
category	RootCauseCategory	not null	MACHINE / MATERIAL / HUMAN
explanation	String	nullable	Detailed explanation of the cause
🌐 API DTOs
IncidentResponse

Represents the API response when retrieving incidents.

Field	Type	Description
id	UUID	Unique incident identifier
title	String	Short description
description	String	Detailed description
priority	String	LOW / MEDIUM / HIGH
status	String	OPEN / IN_PROGRESS / RESOLVED
createdAt	LocalDateTime	Creation timestamp
updatedAt	LocalDateTime	Last updated timestamp
resolvedAt	LocalDateTime	Resolution timestamp (nullable)
assignedTo	String	Assigned user name (nullable)
rootCauseCategory	String	MACHINE / MATERIAL / HUMAN (nullable)
rootCauseExplanation	String	Root cause details (nullable)
slaBreached	Boolean	Whether the incident exceeded SLA
IncidentRequest

Represents data for creating or updating an incident.

Field	Type	Constraints	Description
title	String	not null	Short description
description	String	nullable	Detailed description
priority	String	not null	LOW / MEDIUM / HIGH
status	String	not null	OPEN / IN_PROGRESS / RESOLVED
assignedTo	String	nullable	Name of the assigned user
rootCauseCategory	String	nullable	MACHINE / MATERIAL / HUMAN
rootCauseExplanation	String	nullable	Root cause details
⚙️ Domain Logic Constraints

Status progression: OPEN → IN_PROGRESS → RESOLVED

SLA is calculated from createdAt to resolvedAt

Role validation: only Operator or Manager can be assigned

RootCause is required only when closing an incident (RESOLVED)

🔗 Relationships

No persistent relationships in MVP.
Logical flow:

Incident (domain)
↓
Assignment (role validation)
↓
SLA Calculation
↓
IncidentResponse (API DTO)
📝 Design Guidelines

No @Entity – no database required

Separation of domain models, API DTOs, external DTOs

Use immutable DTOs where possible

Keep SLA and business logic separate from API layer

Future-ready for database or ERP integration

🚀 Future Extension Possibilities

Integration with JPA/Hibernate

Dynamic roles, priorities, and categories

SLA reporting and dashboards

ERP or monitoring system integration

Assignment history and status change tracking

✅ Summary

The PIT MVP:

Is lightweight and stateless

Separates domain models from API models

Embeds predefined roles, statuses, and categories

Tracks SLA and enforces business rules for incidents

Is easily extensible without redesigning architecture