🌊 Use Cases (MVP)

📌 Overview

This document describes the core use cases for the Production Incident Tracker (PIT) MVP.

The system is designed to help manufacturing operations teams efficiently report, assign, track, and resolve production incidents in real time.

The system focuses exclusively on:

Incident creation, status tracking, and assignment

Priority and SLA/time tracking

Root cause capture

Deterministic REST API interactions

No frontend or user interface is included in the MVP

🌍 Incident Management Use Cases
1. Create New Incident

Description:
Create a new production incident with title, description, priority, and assigned personnel.

Endpoint:
POST /incidents

Preconditions:

Request contains valid incident data (title, priority, status).

Assigned user exists in the system.

Postconditions:

Incident is persisted in memory (or database if later extended).

System returns incident ID and details.

Business Rules:

Status defaults to OPEN.

Priority must be one of LOW / MEDIUM / HIGH.

2. Retrieve Incidents

Description:
Retrieve a list of incidents filtered by status, priority, or assigned user.

Endpoint:
GET /incidents?status=OPEN&priority=HIGH&assignee=userId

Preconditions:

Query parameters (optional) are valid.

Postconditions:

System returns a JSON array of matching incidents.

Business Rules:

If no filters are applied, return all incidents.

Results are sorted by creation date descending.

3. Update Incident Status or Assignment

Description:
Update the status or assigned user of an existing incident.

Endpoint:
PUT /incidents/{id}

Preconditions:

Incident ID exists.

New status and/or assignee is valid.

Postconditions:

Incident status or assignment is updated.

History of changes is logged.

Business Rules:

Only valid status transitions are allowed (OPEN → IN_PROGRESS → RESOLVED).

Assignment changes must reference existing users.

4. Capture Root Cause

Description:
Record root cause information for an incident.

Endpoint:
PUT /incidents/{id}/root-cause

Preconditions:

Incident exists.

Root cause category is valid (Machine / Material / Human).

Postconditions:

Root cause information is stored with the incident.

Incident remains in its current status.

Business Rules:

Root cause can be updated but must reference one of the predefined categories.

5. Track SLA / Time to Resolution

Description:
Measure time from incident creation to resolution and flag SLA breaches.

Endpoint:
GET /incidents/{id}/timing

Preconditions:

Incident exists.

Postconditions:

Returns creation timestamp, current timestamp, and duration.

If duration exceeds predefined SLA for priority, SLA breach flag is returned.

Business Rules:

SLA thresholds are: LOW = 48h, MEDIUM = 24h, HIGH = 8h (configurable).

📍 Exceptional Scenarios Use Cases
1. Handle Invalid Incident Data

Description:
Reject requests with missing or invalid fields.

Preconditions:

Required fields (title, priority, status) are missing or invalid.

Postconditions:

HTTP 400 (Bad Request) returned.

Response includes error message specifying required fields.

2. Handle Nonexistent Incident ID

Description:
Reject updates or retrievals for non-existing incident IDs.

Preconditions:

Provided incident ID does not exist.

Postconditions:

HTTP 404 (Not Found) returned.

Clear error message returned.

3. Handle Unexpected Server Errors

Description:
Gracefully handle unexpected failures.

Preconditions:

Any internal exception occurs.

Postconditions:

HTTP 500 (Internal Server Error) returned.

Generic error message included.

No partial or inconsistent data is returned.

🔒 Security & Access

No authentication required in MVP.

Role-based distinction (Operator vs Manager) is embedded in request handling.

API is publicly accessible in MVP.

⚙ System Constraints

Java 8 or higher

Spring Boot backend

REST-only architecture

Embedded configuration for priorities, roles, and categories

Build system: Maven or Gradle

README with build and run instructions

✅ Summary

The MVP supports the following core operations:

Creation, retrieval, update, and assignment of production incidents

Root cause capture and time tracking

SLA monitoring and priority-based handling

Deterministic and transparent business rules

Graceful handling of invalid input, missing resources, and unexpected errors

All use cases are:

Stateless

Deterministic

Designed for future extension, such as advanced analytics, dashboards, or frontend integration