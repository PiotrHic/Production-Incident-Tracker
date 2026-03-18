🌊 Production Incident Tracker – API Documentation (MVP)
📌 Overview

This document describes the REST API endpoints for the Production Incident Tracker (PIT) MVP.

Public REST API (no authentication required in MVP)

Returns JSON responses

Stateless Spring Boot backend

Consistent error response format

Only predefined incident categories, priorities, and roles are supported

🌍 Incident Management API
1. Create New Incident

POST /api/v1/incidents

Request Body:

Parameter	Type	Required	Description
title	String	Yes	Brief description of the incident
description	String	No	Detailed explanation
priority	String	Yes	LOW / MEDIUM / HIGH
assigneeId	String	No	User ID of assigned personnel

Example Request:

POST /api/v1/incidents
{
"title": "Machine overload",
"description": "Conveyor belt stopped unexpectedly",
"priority": "HIGH",
"assigneeId": "user123"
}

✅ 201 Created – Incident Created

{
"id": "incident456",
"title": "Machine overload",
"description": "Conveyor belt stopped unexpectedly",
"priority": "HIGH",
"status": "OPEN",
"assigneeId": "user123",
"createdAt": "2026-03-18T10:15:30.000Z",
"updatedAt": "2026-03-18T10:15:30.000Z"
}

❌ 400 Bad Request – Invalid Input

{
"timestamp": "2026-03-18T10:16:00.000Z",
"status": 400,
"error": "Bad Request",
"message": "Priority must be one of LOW, MEDIUM, HIGH",
"path": "/api/v1/incidents"
}
2. Retrieve Incidents

GET /api/v1/incidents

Query Parameters:

Parameter	Type	Required	Description
status	String	No	Filter by incident status
priority	String	No	Filter by priority
assigneeId	String	No	Filter by assigned user

Example Request:

GET /api/v1/incidents?status=OPEN&priority=HIGH

✅ 200 OK – Incidents List

[
{
"id": "incident456",
"title": "Machine overload",
"description": "Conveyor belt stopped unexpectedly",
"priority": "HIGH",
"status": "OPEN",
"assigneeId": "user123",
"createdAt": "2026-03-18T10:15:30.000Z",
"updatedAt": "2026-03-18T10:15:30.000Z"
}
]

❌ 400 Bad Request – Invalid Filter

{
"timestamp": "2026-03-18T10:17:00.000Z",
"status": 400,
"error": "Bad Request",
"message": "Invalid status value",
"path": "/api/v1/incidents"
}
3. Update Incident

PUT /api/v1/incidents/{id}

Request Body:

Parameter	Type	Required	Description
status	String	No	OPEN / IN_PROGRESS / RESOLVED
assigneeId	String	No	Update assigned user

Example Request:

PUT /api/v1/incidents/incident456
{
"status": "IN_PROGRESS",
"assigneeId": "user789"
}

✅ 200 OK – Incident Updated

{
"id": "incident456",
"title": "Machine overload",
"priority": "HIGH",
"status": "IN_PROGRESS",
"assigneeId": "user789",
"createdAt": "2026-03-18T10:15:30.000Z",
"updatedAt": "2026-03-18T11:00:00.000Z"
}

❌ 404 Not Found – Nonexistent Incident

{
"timestamp": "2026-03-18T11:01:00.000Z",
"status": 404,
"error": "Not Found",
"message": "Incident with ID incident999 not found",
"path": "/api/v1/incidents/incident999"
}
4. Record Root Cause

PUT /api/v1/incidents/{id}/root-cause

Request Body:

Parameter	Type	Required	Description
category	String	Yes	Machine / Material / Human
details	String	No	Free-text explanation

✅ 200 OK – Root Cause Recorded

{
"id": "incident456",
"rootCause": {
"category": "Machine",
"details": "Overheated motor caused belt stoppage"
}
}
5. SLA / Time Tracking

GET /api/v1/incidents/{id}/timing

✅ 200 OK – SLA Info

{
"id": "incident456",
"createdAt": "2026-03-18T10:15:30.000Z",
"resolvedAt": null,
"durationHours": 2.5,
"slaBreached": false
}
⚠️ Error Response Format

All error responses follow a consistent JSON structure:

{
"timestamp": "2026-03-18T10:30:00.000Z",
"status": 400,
"error": "Bad Request",
"message": "Error description",
"path": "/api/v1/endpoint"
}
🔒 Security Rules

No authentication required in MVP

Public REST endpoints

Role-based distinction embedded in API logic (Operator vs Manager)

Invalid input → HTTP 400 Bad Request

Resource not found → HTTP 404

Unexpected server errors → HTTP 500

✅ Summary

This API documentation defines the core MVP endpoints:

Create, retrieve, and update production incidents

Record root cause information

Track SLA and resolution times

Deterministic, rule-based operations

Consistent JSON responses and error handling

Stateless, simple, and extensible backend