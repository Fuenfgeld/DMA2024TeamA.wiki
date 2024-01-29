### Nötige Datentabellen #12

Careplans
-> gibt den Start und Stop der Covid-19 Infektion an
-> REASONDESCRIPTION gibt an, ob COVID-19 oder Suspected COVID-19, hier evtl. herausfiltern

Conditions
-> Gibt die Symptome an

Devices
-> Start/Stop mit Start/Stop der Erkrankung vergleichen und herausfiltern

Disease ->leer

Encounters
-> ENCOUNTERCLASS gibt an ob wellness oder ambulatory,...

Immunizations
-> hier wurden Impfungen aufgeführt, allerdings ohne Corona Impfung, somit eher unnötig?

Medications
-> eher nicht wichtig oder?

Observations
-> einige Laborwerte wurden hier mit aufgeführt, wichtig für den Schwergrad des Verlaufs

Patients
-> Geburtstag, sowie Todestag wichtig (Tote herausfiltern)
-> GENDER und RACE
-> Geburtsort und County

Procedures
-> bei DESCRIPTION wird aufgeführt ob Sauerstoff verabreicht wurde

Supplies
-> evtl. DESCRIPTION mit nutzen

### Schweregrad (SEVIT Score) #16

Gestorben (Patients)
Beatmung (Devices)
Sauerstoff Zugabe (Procedures)
Symptome (Conditions)
Wellness/Ambulatory (Encounters)
Laborwerte (Observations)
Gegeben Medikamente (Medications)