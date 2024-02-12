``` mermaid
---

---
gantt
    dateFormat  YYYY-MM-DD
    title       Projekt **MAP**-Cov
   
    section Organisation
    Projektidee entwickeln              :done,    des0, 2024-01-08,2024-01-14
    County Daten (4)                    :done, 2024-01-13, 1d
    ERM Modell (2)                      :done, after des0, 5d
    ERM in Wiki                         :milestone, 2024-01-26,0d
    Sternschema                         :active, 2024-01-25, 5d

    section Documentation
    Datenmanagementplan                 :active, 2024-01-10, 2024-02-14
    DMP V1                              :milestone, 2024-01-14, 0d
    Integration (DMP->GitHub Wiki) (7)  :done, 2024-01-20
    Metadatenarchitektur                :crit, active, after des2,7d

    section Programmierung
    Datenextraktion/Integration         :crit, done, des1, 2024-01-15,2024-01-21
    SQL Datenbank (1)                       :milestone, 2024-01-20, 0d
    Datawarehouse                       :crit, active, des2, after des1, 7d
    Datenqualitätskonzept               :crit, active, des3, after des2, 7d
    Auswertung                          :crit, active, after des3, 7d
   
    section Wichtig
    Präsentation (6)                    :crit, active, 2024-02-22, 1d
   
    
