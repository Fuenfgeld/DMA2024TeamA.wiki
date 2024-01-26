``` mermaid
---

---
gantt
    dateFormat  YYYY-MM-DD
    title       Projekt
   
    section Organisation
    Projektidee entwickeln              :done,    des0, 2024-01-08,2024-01-14
    ERM Modell                          :done, after des0, 5d

    section Documentation
    Datenmanagementplan                 :active, 2024-01-10, 2024-02-14
    DMP V1                              :milestone, 2024-01-14, 0d
    Integration (GitHub Wiki)           :active, 2024-01-
    Metadatenarchitektur                :crit, active, after des2,7d

    section Programmierung
    Datenextraktion/Integration         :crit, done, des1, 2024-01-15,2024-01-20
    SQL Datenbank                       :milestone, 2024-01-20, 0d
    Datawarehouse                       :crit, active, des2, after des1, 7d
    Datenqualitätskonzept               :crit, active, after des2, 7d
   
    section Wichtig
    Präsentation                       :crit, active, 2024-02-16, 1d
   
    
