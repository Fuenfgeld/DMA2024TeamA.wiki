``` mermaid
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
 Patient {
        string ID
        date Birthdate
        date Deathdate
        string SSN
        string Drivers
        string Passport
        string Prefix
        string First
        string Last
        string Suffix
        string Maiden
        string Marital
        string Race
        string Ethnicity
        string Gender
        string Birthplace
        string Address
        string City
        string State
        string County
        string ZIP
        int LAT
        int LON
        int healthcare_expense
        int healthcare_coverage
    }
 Conditions {
        string Patient 
        date Start
        date Stop
        string Encounter
        string Code
        string Desription
     }
 Medications {
        string Patient
        date Start
        date Stop
        string Payer
        string Encounter
        string Code
        string Description 
        int Base_cost
        int payer_coverage
        int Dispenses
        int Total_cost
        string Reasoncode
        string Reasondescription
     }
 Careplans {
        string Patient
        date Start
        date Stop
        string Patient
        string Encounter
        string Code
        string Description
        string Reasoncode
        string Reasondescription
     }
 Immunisations {
        date Date
        string Patient
        string Encounter
        string Code
        string Decritpion
        int Base_cost
     }
 Observations {
        date Date
        string Patient
        string Encounter
        string Code
        string Description
        string Value
        string Units
        string Type
     }
 Devices {
        date Start
        date Stop
        string Patient
        string Enounter
        string Code
        string Description
        string UID
     }
Procedures {
        date Date
        string Patient
        string Encounter
        string Code
        string Description
        int Base_cost
        string Reasoncode
        string Reasondescription
     }
Encounters {
        string ID
        date Start
        date Stop
        string Patient
        string Organisations
        string Provider
        string Payer
        string Encounterclass
        string Code
        string Description
        int Base_encounter_cost
        int Total_claim_cost
        int payer_coverage
        string Reasoncode
        string Reasondescription
}
```

![](https://ibb.co/myh6nzQ)
