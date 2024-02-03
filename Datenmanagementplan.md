
Projekt ID | mapcov_2024-01-14 - 2024-02-22 
-- | --
Projektname |  **MAP-C**ov Projekt
Projektfrage | Wie hängt die Bevölkerungsdichte mit dem Covid-19-Verlauf zusammen? <br> Welcher Zusammenhang besteht zwischen Wohnort und Beatmung während der Covid-19-Erkrankung?
Projektbeschreibung mit Datensatzbeschreibung | Im geplanten Projekt soll die Wahrscheinlichkeit an Covid-19 zu erkranken, retrospektiv auf Basis von synthetischen Daten untersucht werden. Ein besonderes Augenmerk soll dabei auf den Wohnort der Patienten gelegt werden. Zu diesem Zweck werden wir auf die Bevölkerungszahlen der Counties von Massachusetts zurückgreifen, welche unter https://worldpopulationreview.com/states/massachusetts/counties bereitgestellt wurden. Obwohl es sich um synthetische Daten handelt, werden wir die Daten so behandeln, wie auch mit sensitiven Patientendaten umgegangen wird. 
Projektlaufzeit (Beginn/Ende) | Projekt: 2024-01-08 bis 2024-02-18 <br> Datenerhebung: bereits abgeschlossen
Forschungsförderer und –programm bzw. Eigenfinanzierung | Graduate School Rhein-Neckar <br> Forschungsprogramm: Master BIDS
Projektleiter ICON |  Team A
Studienleiter (Principal Investigator), falls bekannt ORCID | Jan-Erik Weixler<br>Christiane Vieweg<br>Ute Mauer<br>Alissia Kuhl (0009-0002-1281-8603)
Zuständige Ethikkommission,Votum |  Medizinische Fakultät Mannheim, Forschungsgebäude, Haus 42 - Ebene 3 <br> Positives Votum der Ethikkommission 
Relevante Policies (falls vorhanden) | Research Data Policy:Richtlinien für das Management von Forschungsdaten<br>Z.B. DIZ Geschäftsordnung/Nutzungsordnung
Zu beachtende Vorgaben von Dritten, optional |  Das Projekt erfolgt ohne die Unterstützung Dritter
Geplantes Publikationsdatum / Zeitraum der Datenpublikation | 18.02.2024
Geplante Kosten (falls Kosten nicht durch Dritte getragen werden, z.B. für Datenmanagement (FAIRe Daten), Archivierung) |  
Datum der Erstellung/Änderung DMP, Version | 17-01-2024 Version 1.0 (Erstellung) <br> 24-01-2024 Version 1.1 (Integration in das Github Wiki)

# Datenmanagement<br> 
## Datenerhebung <br>
(Daten generieren und bearbeiten)
### Beschreibung der Forschungsdaten<br>
Es handelt sich um synthetische Patientendaten bzw. frei verfügbare Bevölkerungsdaten. Aus diesem Grunde wird keine Einverständniserklärung benötigt.Eine Sekundäranalyse der folgenden Variablen erfolgt auf existierenden Datenbeständen:Variablen! <br>
Verarbeitungsschritte der Rohdaten und Datenanalyse: Transkription, Bereinigung, Anonymisierung, Die statistische Analyse erfolgt mit Python (Matplot.lib, pandas, numpy) und SQL in Google ColabBook <br>
### Maßnahmen zur Qualitätssicherung
Die Qualität der Daten wird auf Plausibilität überprüft. Mittels entsprechenden SQL-Anfragen werden Datensätze im Data Warehouse bearbeitet.
### Tabelle patients
Patienten, bei denen das Todesdatum vor dem ersten Auftreten des Coronavirus liegt, werden aus der Analyse ausgeschlossen.
### Tabelle encounters
Encounter, die nach dem Todesdatum des Patienten stattfanden, werden aus der Analyse ausgeschlossen.
## Datenspeicherung und Datenzugriff

### Datenorganisation inklusive Versionierung
Projektname <br>
ID_Version <br>
Die Daten liegen im csv Format vor. Generierte Daten werden ebenfalls als csv gespeichert. Die Bearbeitung der Daten erfolgt nach Transformation in eine SQL Datenbank. Einzelne Bearbeitungsschritte werden über GitHub dokumentiert, kommentiert und gesichert. https://github.com/Fuenfgeld/DMA2024TeamA ## Datenerhaltung (inkl. Speicherung und Backup) Speicherung und Backup werden während der Projektlaufzeit durch alle Studienleiter sichergestellt. Das Backup erfolgt kontinuierlich auf dem bereitgestellten Server und extern einmal wöchentlich.
### Zugriffssicherheit
Als synthetische Daten unterliegen die Daten keinen strengen Datenschutzrichtlinien. Die Daten können einem breiteren Publikum zugänglich gemacht werden, wie es bereits unter "https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary#patients"

### Technische und organisatorische Schutzmaßnahmen der Daten 
(Verschlüsselung, Passwortschutz, Firewall, …), auch während des Transfers. Beschreibung des Rechtemanagements (Beratung IT?) 

## Datendokumentation und Metadaten erstellen
Eine Dokumentation der Forschungsdaten und damit verbundenen Metadaten für die (Roh-) Datensätze, die Transformationen sowie der Ergebnisse wird angefertigt und im GitHub Repository gespeichert. Eine zusätzliche Dokumentation der Forschungsdaten erfolgt über Schlagwörter nach fachspezifischen Thesauri xy
Folgende Dateien werden erstellt unter Beschreibung der benutzten Datenelemente und Formate und Metadaten: Auflistung aller generierten relevanten (Roh-) Datensätze

### Auflistung aller relevanten Methoden und Programme
- Google ColabBook 
- Python mit seinen Erweiterungsmodulen
- SQL als Anfragesprache

### Auflistung der Ergebnisdateien
- SQL Datenbank 

## Publikation, Verfügbarmachung der Daten
Die synthetischen Daten sind bereits öffentlich verfügbar unter href="https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary#patients" 
Zusammengestellte Bevölkerungsdaten aus href="https://worldpopulationreview.com/states/massachusetts/counties" werden im Repository zur Verfügung gestellt. Die erstellte Datenbank, auf welcher Analysen und Auswertungen durchgeführt wurden, wird ebenfalls im Repository abgelegt. Synthetische Daten sind künstlich und unterliegen deshalb keinen Datenschutzgesetzen. Die Verfügbarmachung und Bereitstellung der Daten erfolgt über das Repositorium von GitHub.

## Urheberrechte
Liegen bei den contributors von synthea Copyright 2017-2023 The MITRE Corporation
Licensed under the Apache License, Version 2.0 <br>
<img src="https://lh7-eu.googleusercontent.com/LfB5_fn5LL75cPM6AdC_OWUWNkUGgW4ZuKh2B2LhDGW2vmNFtb2TmsU6ljS1j_WJ9gjN-7IkTsk0YEsFMrHkoC3gxRN3CJ4YRpTOf95tsvC2AXJgjVGLP7IaboQZ339rFVjXnNY6s21KKEv8YziFGSo" width="196" height="80" style="margin-left:0px;margin-top:0px;" />

<img src="https://lh7-eu.googleusercontent.com/HdUwviQIuaLxSnlJC9D4OwaJqBMv8HpbcIoMCHkXrFecu0KGdwoIooPyxlgmYX6lrwfKhN4-d2HOTzyZ1z2IG5knD7_cu7goHTInHx4dp5c8F8DR14HQPg6wwudDAlguJeRanomDLuyZLWr-il1KbTI" />

Wie in den Regeln zur guten wissenschaftlichen Praxis der DFG vorgesehen, werden die Forschungsdaten und der Code für deren Auswertung mind. 10 Jahre archiviert. Die Langzeitarchivierung erfolgt über das HLU in der heiCloud der Universität Heidelberg. Zusätzlich werden die Projektergebnisse und alle relevanten Forschungsdaten für xx Jahre wo abgelegt<b>

## Projektbeschreibung mit Datensatzbeschreibung 
Im geplanten Projekt soll die Wahrscheinlichkeit an Covid-19 zu erkranken, auf Basis von synthetischen Daten untersucht werden. Ein besonderes Augenmerk soll dabei auf den Wohnort der Patienten gelegt werden. Zu diesem Zweck werden wir auf die Bevölkerungszahlen der Counties von Massachusetts zurückgreifen, welche unter https://worldpopulationreview.com/states/massachusetts/counties 
bereitgestellt wurden.

### Projektlaufzeit 
Das Projekt beginnt am 2024-01-08 und läuft bis zum 2024-02-18. Die Datenerhebung für das eigenfinanzierte Projekt ist bereits abgeschlossen. Das Projekt findet unter der Supervision des Master BIDS Programms statt. 


### Studienleiter
| Studienleiter| Kontakt| ORCHID
| -------- | -------- | -------- |
| Jan-Erik Weixler|jan-erik.weixler@master-bids.de | 
| Christiane Vieweg|christiane.vieweg@master-bids.de   | 
| Ute Mauer|ute.mauer@master-bids.de   | 
| Alissia Kuhl| alissia.kuhl@master-bids.de  | (0009-0002-1281-8603) |

### Forscher

| Forscher| Kontakt| 
| -------- | -------- |
| Jan-Erik Weixler|jan-erik.weixler@master-bids.de | 
| Christiane Vieweg|christiane.vieweg@master-bids.de   | 
| Ute Mauer|ute.mauer@master-bids.de   | 
| Alissia Kuhl| alissia.kuhl@master-bids.de  |

Zu den Aufgaben der Forschern zählt die Aufarbeitung und Auswertung der Daten. Die Forscher stehen im engen Austausch mit den Datenmanagern. 

### Datenmanager

| Datenmanager | Kontakt|
| -------- | -------- |
| Jan-Erik Weixler|jan-erik.weixler@master-bids.de | 
| Christiane Vieweg|christiane.vieweg@master-bids.de   | 
| Ute Mauer|ute.mauer@master-bids.de   | 
| Alissia Kuhl| alissia.kuhl@master-bids.de  |

Zu den Verantwortlichkeiten der Datenmanager zählt die Organisation des Datenmanagements und der sicheren Speicherung und Langzeitarchivierung der generierten digitalen Forschungsdaten

### Relevante Policies (falls vorhanden)
Research Data Policy:
Richtlinien für das Management von Forschungsdaten
Z.B. DIZ Geschäftsordnung/Nutzungsordnung
Zu beachtende Vorgaben von Dritten, optional
Externe Partner




## Datenmanagement

### Datenerhebung 
Es handelt sich um bereits erhobene Daten aus Krankenhäusern und Arztpraxen in Massachusetts 

### Beschreibung der Forschungsdaten
Es handelt sich um synthetische Patientendaten bzw. frei verfügbare Bevölkerungsdaten. Aus diesem Grunde wird keine Einverständniserklärung benötigt.
Eine Sekundäranalyse der folgenden Variablen erfolgt auf existierenden Datenbeständen:
Variablen!


### Verarbeitungsschritte der Rohdaten und Datenanalyse
Transkription, 
Bereinigung, 
Anonymisierung
Die statistische Analyse erfolgt mithilfe von Python und seinen Erweiterungsmodulen wie Matplot.lib, pandas, numpy und SQL-Anfragen im Google ColabBook


### Maßnahmen zur Qualitätssicherung
Die Qualität der Daten wird auf Plausibilität überprüft. Mittels entsprechenden SQL-Anfragen werden Datensätze herausgefiltert, bei denen das Todesdatum der Patienten vor dem ersten Auftreten des Coronavirus liegt.

## Datenspeicherung und Datenzugriff

### Datenorganisation inklusive Versionierung
Die Ordnerstruktur ist hierarchisch klar organisiert.  
Dateien sind eindeutig identifizierbar und versioniert gemäß der Namenskonvention:  
<Projektname>_<Datensatzname>_ID_Version (**F**AI**R**) 

Die Daten liegen im csv Format vor.  
Generierte Daten werden ebenfalls als csv oder SQL-Datenbank gespeichert.  
Die Bearbeitung der Daten erfolgt nach Transformation in eine SQL Datenbank.  
![image (1)](https://github.com/Fuenfgeld/DMA2024TeamA/assets/156669315/9c816184-bad6-48bf-b2dd-b6eb0bc86fcb)

Die Daten werden in Form einer Datenbank aufbewahrt und im GitHub Repository verfügbar gemacht.

Einzelne Bearbeitungsschritte werden über GitHub dokumentiert, kommentiert und gesichert. 
https://github.com/Fuenfgeld/DMA2024TeamA 


## Datenerhaltung (inkl. Speicherung und Backup)
Speicherung und Backup werden während der Projektlaufzeit durch alle Studienleiter sichergestellt.
Das Backup erfolgt kontinuierlich auf dem bereitgestellten Server und extern einmal wöchentlich.



### Zugriffssicherheit
Als synthetische Daten unterliegen die Daten keinen strengen Datenschutzrichtlinien. Die Daten können einem breiteren Publikum zugänglich gemacht werden, wie es bereits unter https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary#patients gemacht wurde (FAIR).

Technische und organisatorische Schutzmaßnahmen der Daten wie Verschlüsselung, Passwortschutz und Firewall werden eingesetzt und auch während des Transfers genutzt. Die Beratung erfolgt durch die IT Abteilung.



## Datendokumentation und Metadaten erstellen

Eine Dokumentation der Forschungsdaten und damit verbundenen Metadaten für die (Roh-) Datensätze, die Transformationen sowie der Ergebnisse wird angefertigt und im GitHub Repository gespeichert 

Eine zusätzliche Dokumentation der Forschungsdaten erfolgt über Schlagwörter nach fachspezifischen Thesauri xy
Folgende Dateien werden erstellt unter Beschreibung der benutzten Datenelemente und Formate und Metadaten:
Auflistung aller generierten relevanten (Roh-) Datensätze 
Auflistung aller relevanten Methoden, Programme, log-files
Auflistung der Ergebnisdateien

## Data Sharing

### Publikation, Verfügbarmachung der Daten

Die synthetischen Daten sind bereits öffentlich verfügbar unter https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary#patients 
Zusammengestellte Bevölkerungsdaten aus https://worldpopulationreview.com/states/massachusetts/counties werden im Repository zur Verfügung gestellt. Die erstellte Datenbank, auf welcher Analysen und Auswertungen durchgeführt wurden, wird ebenfalls im Repository abgelegt. Synthetische Daten sind künstlich und unterliegen deshalb keinen Datenschutzgesetzen (FAIR)

Die Verfügbarmachung und Bereitstellung der Daten erfolgt über das Repositorium von GitHub.
Urheberrechte: Liegen bei den contributors von synthea Copyright 2017-2023 The MITRE Corporation

Licensed under the Apache License, Version 2.0 <br>

Lizenztyp: Creative Commons CC BY Lizenz.


## Langzeitarchivierung
Wie in den Regeln zur guten wissenschaftlichen Praxis der DFG vorgesehen, werden die Forschungsdaten und der Code für deren Auswertung mind. 10 Jahre archiviert. 

Die Langzeitarchivierung erfolgt über das GitHub Repository. Zusätzlich werden die Projektergebnisse und alle relevanten Forschungsdaten für 10 Jahre aud einer externen Festplatte verschlüsselt abgelegt.
Die zu erwartende Gesamtgröße beträgt maximal 20 GB.
Zusätzlich werden alle Daten intern in einem shared Space mit Identitätskontrolle abgelegt.

