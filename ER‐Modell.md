``` mermaid
---
title: Covid-19
---
   erDiagram
Patient ||--o{ Immunisations : mit
Immunisations ||--|{ Encounters : mit
Patient ||--o{ Observations : mit
Observations ||--|{ Encounters : mit
Patient ||--o{ Careplans : mit
Careplans ||--|{ Encounters : mit
Patient ||--o{ Conditions : mit
Conditions ||--|{ Encounters : mit
Patient ||--o{ Devices : mit
Devices ||--|{ Encounters : mit
Patient ||--o{ Procedures : mit
Procedures ||--|{ Encounters : mit
Patient ||--o{ Medications : mit
Patient ||--o{ County : mit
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
County  {
        string county
        int population
        int density
        bool seaside
}
```
