🚀 Production Incident Tracker – Implementation Plan (MVP)
📌 Overview

This document defines a step-by-step implementation plan for the PIT MVP.

It ensures:

Clean layered architecture

Deterministic business logic for incident management

Stateless, in-memory operation (no database)

Focus areas:

Incident creation, update, and retrieval

Status transitions and priority validation

Role-based assignments

SLA/time tracking

Root cause capture

🛠️ Step 1 – Project Setup

Create a Spring Boot project:

Java 8+

Dependencies:

Spring Web

Validation (spring-boot-starter-validation)

Lombok (optional)

Spring Boot Test

Jackson

Configure:

application.yml

SLA thresholds (optional configuration)

Maven or Gradle build structure

Basic package structure

🛠️ Step 2 – Define Package Structure
com.example.pitservice
├── api
│   ├── controller
│   └── dto
├── domain
│   ├── model
│   └── service
├── repository
│   └── inmemory
├── config
├── exception
└── common

Ensure strict separation between:

API layer

Domain/service logic

Repository/configuration

🛠️ Step 3 – Domain Model

Implement core domain models:

Incident

id (UUID)

title

description

priority (LOW / MEDIUM / HIGH)

status (OPEN / IN_PROGRESS / RESOLVED)

timestamps: createdAt, updatedAt, resolvedAt

assignedTo (optional)

rootCause (optional)

RootCause

category (MACHINE / MATERIAL / HUMAN)

explanation (optional)

Implement in-memory repository:

Store incidents in memory

Support retrieval by ID, status, or priority

Support assignment and SLA tracking

Designed for easy future persistence integration

🛠️ Step 4 – Service Layer

Implement IncidentService:

Responsibilities:

Validate input (title, priority, status, assigned role)

Enforce status transitions: OPEN → IN_PROGRESS → RESOLVED

Enforce root cause requirement when status = RESOLVED

Track SLA and determine slaBreached

Retrieve and filter incidents by criteria

Return IncidentResponse DTOs

Rules:

No business logic in controllers

SLA calculation in service only

🛠️ Step 5 – Controller Layer

Implement IncidentController:

Endpoints:

POST /api/v1/incidents → create new incident

PUT /api/v1/incidents/{id} → update incident

GET /api/v1/incidents/{id} → retrieve single incident

GET /api/v1/incidents → query incidents by status/priority

Responsibilities:

Validate input format

Delegate all business logic to service

Map exceptions to HTTP status codes

Return structured JSON responses

🛠️ Step 6 – Validation & Error Handling

Implement exceptions:

InvalidRequestException → invalid input

ResourceNotFoundException → incident not found

SlaBreachException → optional SLA warning

Create GlobalExceptionHandler:

Consistent JSON error structure

Map:

400 → validation errors

404 → resource not found

500 → unexpected system errors

🛠️ Step 7 – Testing

Unit Tests:

Status transition rules

Priority and role validation

SLA calculation and breach detection

Root cause enforcement

Integration Tests:

Controller → Service flow using MockMvc

Validate query filtering and response mapping

Edge cases: missing fields, SLA boundary, multiple incidents with same priority

Optional End-to-End Tests:

Full incident lifecycle: create → update → resolve

Verify SLA and root cause rules enforced

🛠️ Step 8 – API Documentation

Document endpoints, request/response examples, and error scenarios

Optional: OpenAPI / Swagger

🛠️ Step 9 – Deployment

Prepare deployment configuration:

JVM memory and timeout settings

Environment-based SLA thresholds or config (optional)

Deploy to: Render, Railway, Docker container

Validate:

Endpoint accessibility

Correct validation and error handling

📌 Key Notes

Follow layered architecture: Controller → Service → Repository

Controllers contain no business logic

Services enforce all business rules (status, role, SLA, root cause)

In-memory repository isolated from service logic

API must remain deterministic and stateless

⚙️ Recommended Order of Implementation

Project setup

Domain models (Incident, RootCause)

In-memory repository

Service layer logic

Controller endpoints

Exception handling

Unit tests

Integration tests

API documentation

Deployment

✅ MVP Completion Criteria

REST endpoints for creating, updating, and querying incidents

Role-based assignment enforced

Status transition rules applied

SLA tracking and breach detection implemented

Root cause capture for RESOLVED incidents

Unit and integration tests passing

Application deployable with environment-based configuration