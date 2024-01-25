```mermaid
---
title: Covid-19
---
   erDiagram
Patient ||--o{ Immunisations : erhaelt
Immunisations ||--|{ Encounters : contains
Patient ||--o{ Observations : erhaelt
Observations ||--|{ Encounters : contains
Patient ||--o{ Careplans : erhaelt
Careplans ||--|{ Encounters : contains
Patient ||--o{ Conditions : erhaelt
Conditions ||--|{ Encounters : contains
Patient ||--o{ Devices : erhaelt
Devices ||--|{ Encounters : contains
Patient ||--o{ Procedures : erhaelt
Procedures ||--|{ Encounters : contains
Patient ||--o{ Medications : erhaelt
```