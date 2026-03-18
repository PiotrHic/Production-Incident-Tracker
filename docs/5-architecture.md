🏗️ Production Incident Tracker – Architecture (MVP)
📌 Overview

The application is a Spring Boot backend following layered architecture principles.

It is designed to:

Expose a public REST API for incident management

Track production incidents, assignments, root causes, and SLA times

Apply deterministic business rules for incident handling

Remain stateless and lightweight (no database in MVP)

Focus on clean separation of concerns, testability, and extensibility

⚙️ Architectural Style

Monolithic backend (single deployable service)

Layered architecture

Stateless REST API

No persistence layer (MVP)

Synchronous internal processing

Clear separation between:

Domain logic

API layer

In-memory configuration

🏛️ Application Layers
1️⃣ Controller Layer

Responsibility:

Handle HTTP requests and responses

Validate input parameters

Delegate logic to service layer

Return structured JSON responses

Key Components:

IncidentController

Rules:

Controllers must not contain business logic

Controllers must not access configuration or repositories directly

Only coordinate: request → service → response

2️⃣ Service Layer

Responsibility:

Implement business rules

Validate role-based assignments

Track SLA and resolution times

Manage incident creation, update, and retrieval

Key Components:

IncidentService

Notes:

Annotated with @Service

Handles all domain logic: status transitions, SLA checks, priority rules

Fully unit-testable

3️⃣ Domain Layer

Responsibility:

Represent core business concepts

Encapsulate incident rules and SLA calculations

Key Models:

Incident

RootCause

Enums: Status, Priority, RootCauseCategory, Role

Notes:

Independent of REST or DTOs

Contains validation and filtering rules (e.g., role assignment, SLA)

No persistence annotations in MVP

4️⃣ Configuration Layer

Responsibility:

Provide embedded roles, priorities, statuses, and root cause categories

Allow easy future extension

Key Component:

InMemoryConfigRepository

Design:

Stores predefined data: Operator/Manager, LOW/MEDIUM/HIGH, OPEN/IN_PROGRESS/RESOLVED, Machine/Material/Human

Could later be replaced by a database-backed repository

5️⃣ DTO Layer

Responsibility:

Define API request/response structures

Separate internal domain models from API contracts

Key DTOs:

IncidentRequest

IncidentResponse

Rules:

Do not expose domain objects directly

Keep API contract stable

6️⃣ Exception Handling Layer

Responsibility:

Centralized error handling

Provide consistent JSON error responses

Key Component:

GlobalExceptionHandler

Custom Exceptions:

InvalidRequestException

ResourceNotFoundException

SlaBreachException

Behavior:

400 → Validation errors

404 → Resource not found

500 → Unexpected server errors

7️⃣ Configuration & Properties Layer

Responsibility:

Define beans and application properties

Configure application behavior

Key Components:

AppConfig

application.yml

Properties:

SLA thresholds

Timezone or formatting options

Feature toggles for future enhancements

🔄 Request Flow Example – Create Incident

HTTP request reaches IncidentController

Input parameters validated (title, priority, assigned role)

IncidentService invoked

Service creates Incident domain object

SLA and root cause rules applied

Incident stored in in-memory repository

IncidentResponse returned to client

🧪 Testing Strategy

Unit Tests:

Status transition logic

SLA calculation

Role-based assignment rules

Integration Tests:

Controller → Service flow

Mocked in-memory repository

Error scenarios: invalid input, resource not found, SLA breach

✨ Extensibility

The architecture allows easy future extensions:

Add persistent database for incidents and history

Add advanced SLA reporting and dashboards

Add authentication and authorization (Spring Security)

Add external integrations (ERP, monitoring systems)

Implement caching (e.g., Redis)

Add multi-day or historical incident analytics

🗝️ Key Design Decisions

No database in MVP (stateless design)

Embedded roles, statuses, and root causes for simplicity

Controllers contain zero business logic

SLA and assignment rules centralized in service/domain layer

Deterministic business rules applied consistently

Centralized exception handling

🧱 High-Level Component Diagram (Conceptual)
Client
↓
IncidentController
↓
IncidentService (Business Logic)
↓
InMemoryConfigRepository
↓
Incident / RootCause Domain Models

✅ Summary

The PIT MVP architecture ensures:

Clean separation of responsibilities

High testability

Clear enforcement of business rules

Stateless and scalable REST service

Simple but extensible foundation for future enhancements