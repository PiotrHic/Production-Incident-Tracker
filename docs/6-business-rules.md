📋 Production Incident Tracker – Business Rules & Validation (MVP)
📌 Overview

This document defines business rules and validation constraints for the PIT MVP.

It ensures deterministic, transparent, and consistent incident handling.

Validation occurs at both:

API layer (controller)

Service layer (domain logic)

Focus areas include:

Incident creation and update

Status transitions

Role-based assignment

SLA/time tracking

No authentication is required in the MVP.

All data is in-memory, with preconfigured roles, statuses, priorities, and root cause categories.

📅 Incident Input Rules
Required Fields

title – mandatory

priority – mandatory (LOW / MEDIUM / HIGH)

status – mandatory (OPEN / IN_PROGRESS / RESOLVED)

Optional fields:

description

assignedTo (role must be Operator or Manager)

rootCauseCategory (required only when status = RESOLVED)

rootCauseExplanation (required only when status = RESOLVED)

Format & Validation Rules
Field	Rule	Error Response
title	Must not be empty	400 Bad Request
priority	Must be LOW, MEDIUM, HIGH	400 Bad Request
status	Must be OPEN, IN_PROGRESS, RESOLVED	400 Bad Request
assignedTo	Must correspond to valid role (Operator / Manager)	400 Bad Request
rootCauseCategory	Must be MACHINE / MATERIAL / HUMAN if status = RESOLVED	400 Bad Request
rootCauseExplanation	Must be non-empty if status = RESOLVED	400 Bad Request
Status Transition Rules

OPEN → IN_PROGRESS → RESOLVED only

Cannot skip intermediate statuses

Cannot revert to previous status in MVP

🌐 Assignment & Role Rules

Only predefined roles allowed: Operator, Manager

An incident can be assigned to one user at a time

Assignment history tracked internally

Service layer enforces role validation

⏱ SLA & Time Rules

SLA is calculated from createdAt → resolvedAt

If resolvedAt exceeds SLA threshold → slaBreached = true

SLA rules enforced only in service layer

SLA breaches included in API response; not treated as errors

⚠ Exceptional Scenarios & Error Responses
Scenario	Response
Invalid input (missing title, invalid priority/status)	400 Bad Request
Resource not found (incident ID does not exist)	404 Not Found
Service failure / unexpected error	500 Internal Server Error
SLA breach	Included in IncidentResponse (slaBreached = true), not an error

Error response format:

{
"timestamp": "2026-03-18T12:34:56.789Z",
"status": 400,
"error": "Bad Request",
"message": "Priority must be LOW, MEDIUM, or HIGH.",
"path": "/api/v1/incidents"
}
🧠 Service Layer Enforcement

The service layer is responsible for:

Validating role-based assignments

Enforcing status transition rules

Calculating SLA and resolution times

Ensuring root cause capture when resolving incidents

Returning consistent domain data to controllers

Controllers are responsible only for:

Validating input format

Returning correct HTTP status codes

🗝️ Key Business Guarantees

Deterministic incident handling – same input → same outcome

Transparent SLA and role-based rules

No partial or inconsistent data

Clear distinction between:

Invalid request → 400

Incident not found → 404

System failure → 500

SLA breach → 200, included in response

✅ Summary

The MVP business rules ensure:

Strict role, status, and priority validation

Clear and predictable status transitions

SLA and root cause enforcement at the service layer

Safe, stateless, in-memory operations

Deterministic and testable behavior

Clean separation between controller, service, and domain logic