          ┌───────────────┐
          │    Client     │
          └───────┬───────┘
                  │ HTTP Request
          ┌───────▼────────┐
          │  Controller    │
          │ (IncidentController) │
          └───────┬────────┘
                  │ Delegates
          ┌───────▼────────┐
          │   Service      │
          │  (IncidentService) │
          └───────┬────────┘
                  │ Calls
          ┌───────▼────────┐
          │ Repository Layer │
          │ (InMemoryIncidentRepository) │
          └────────┬────────┘
                   │ Stores/Retrieves
          ┌────────▼────────┐
          │ In-Memory Data  │
          │   Storage       │
          └─────────────────┘

Other Components:

┌─────────────────────────────────────────┐
│ Domain Layer                             │
│  - Incident                              │
│  - RootCause                              │
│ (Business rules: status, SLA, assignment) │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│ DTO Layer                                 │
│  - IncidentRequest                         │
│  - IncidentResponse                        │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│ Exception Handling Layer                  │
│  - GlobalExceptionHandler                │
│  - InvalidRequestException                │
│  - ResourceNotFoundException              │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│ Configuration Layer                       │
│  - AppConfig                              │
│  - application.yml                         │
│  - SLA thresholds / environment config    │
└─────────────────────────────────────────┘