🧪 Production Incident Tracker – Testing Strategy (MVP)
📌 Overview

This document defines the testing strategy for the PIT MVP.

It ensures correctness of:

Incident business rules (status transitions, role-based assignments, SLA)

REST API behavior (creation, update, retrieval)

In-memory repository handling

Error handling and validation

Covers unit tests, integration tests, and optional end-to-end scenarios.

Focus areas:

Field validation (title, priority, status, assigned roles)

Status transition rules

SLA calculations

Root cause capture

Deterministic behavior for edge cases

All tests isolate external dependencies, as the system is stateless and in-memory in MVP.

🧩 Unit Tests
Service Layer

Purpose:
Validate core business rules in isolation from external systems.

Target Class:
IncidentService

Example Test Scenarios:

Validation Rules

Missing or invalid title → exception

Invalid priority/status → exception

Assignment to invalid role → exception

Status Transitions

OPEN → IN_PROGRESS → RESOLVED allowed

Skipped transitions → exception

Attempt to revert status → exception

SLA & Time Tracking

createdAt → resolvedAt calculation

SLA breach correctly flagged (slaBreached = true)

SLA not breached → slaBreached = false

Root Cause Enforcement

rootCauseCategory and rootCauseExplanation required only for RESOLVED incidents

Null root cause when status = RESOLVED → exception

Tools:

JUnit 5

Mockito (mock in-memory repository)

AssertJ for assertions

Repository Layer (Optional)

Purpose:

Validate in-memory storage/retrieval logic

Target Class:

InMemoryIncidentRepository

Example Scenarios:

Create incident → verify stored correctly

Update incident → verify status and SLA updated

Retrieve by ID, status, or priority → returns correct incidents

🌐 Integration Tests
Controller Layer

Purpose:
Validate full request → service → response flow.

Target Class:
IncidentController

Example Scenarios:

Valid Requests

POST /api/v1/incidents → returns 201 Created, response includes all fields

GET /api/v1/incidents/{id} → returns 200 OK with correct incident data

Filtering by status or priority → correct subset returned

Invalid Inputs

Missing required fields → 400 Bad Request

Invalid priority/status → 400 Bad Request

Invalid ID for GET → 404 Not Found

SLA & Root Cause

SLA breach included in response

RESOLVED incidents without root cause → 400 Bad Request

Tools:

@SpringBootTest

MockMvc

Mocked in-memory repository bean

🏁 End-to-End Tests

Purpose:
Validate full system behavior from HTTP request to final response.

Example Scenarios:

Create multiple incidents with various priorities/statuses

Verify status transitions enforce rules

Verify SLA breach flagged correctly

Retrieve incidents → filtered by status/priority

RESOLVED incident missing root cause → returns 400

Tools:

SpringBootTest (full context)

RestAssured (optional)

Testcontainers (optional for future DB integration)

🔄 Continuous Testing

Run all unit and integration tests on every commit

Ensure 100% coverage of:

Status transition logic

SLA calculation

Role-based assignment

Root cause enforcement

Fail build if any business rule test fails

📊 Edge Case Testing

Status at boundaries (OPEN → RESOLVED without IN_PROGRESS → should fail)

SLA exactly at threshold → test boundary behavior

Null or empty optional fields (description, assignedTo)

Multiple incidents with same priority/status

Attempt to assign invalid roles

SLA breach at exact limit

⚠️ Error Handling Tests

Missing required fields → 400 Bad Request

Invalid priority/status → 400 Bad Request

Incident not found → 404 Not Found

System exception → 500 Internal Server Error

💡 Performance Considerations (Basic MVP)

Incident evaluation for ≤5 simultaneous operations is fast

No blocking or long-running operations

SLA calculations are lightweight

🧠 Test Isolation Rules

Unit tests: isolate service layer, do not depend on controller or repository context

Integration tests: mock repository, use deterministic data

No shared mutable state between tests

✅ Summary

The PIT MVP testing strategy ensures:

Strict validation of priority, status, and role rules

Deterministic and predictable incident handling

Proper SLA and root cause enforcement

Robust API validation and error handling

High test coverage of business-critical logic

Isolated, stateless, and CI/CD friendly

Ready for future expansion (caching, database integration, authentication)