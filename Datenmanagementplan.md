
Projekt ID | mapcov_2024-01-14 - 2024-02-22 
-- | --
Projektname |  **MAP-C**ov Projekt
Projektfrage | Wie hängt die Bevölkerungsdichte mit dem Covid-19-Verlauf zusammen? <br> Welcher Zusammenhang besteht zwischen Wohnort und Beatmung während der Covid-19-Erkrankung?
Projektbeschreibung mit Datensatzbeschreibung | Im geplanten Projekt soll die Wahrscheinlichkeit an Covid-19 zu erkranken, retrospektiv auf Basis von synthetischen Daten untersucht werden. Ein besonderes Augenmerk soll dabei auf den Wohnort der Patienten gelegt werden. Zu diesem Zweck werden wir auf die Bevölkerungszahlen der Counties von Massachusetts zurückgreifen, welche unter [World Population Review](https://worldpopulationreview.com/states/massachusetts/counties ) bereitgestellt wurden. Obwohl es sich um synthetische Daten handelt, werden wir die Daten so behandeln, wie auch mit sensitiven Patientendaten umgegangen wird. 
Projektlaufzeit (Beginn/Ende) | Projekt: 2024-01-08 bis 2024-02-18 <br> Datenerhebung: bereits abgeschlossen
Forschungsförderer und –programm bzw. Eigenfinanzierung | Graduate School Rhein-Neckar <br> Forschungsprogramm: Master BIDS
Projektleiter ICON | Maximilian Fünfgeld
Studienleiter (Principal Investigator), falls bekannt ORCID | Jan-Erik Weixler<br>Christiane Vieweg<br>Ute Mauer<br>Alissia Kuhl (0009-0002-1281-8603)
Datenmanager | Jan-Erik Weixler<br>Christiane Vieweg<br>Ute Mauer<br>Alissia Kuhl
Zuständige Ethikkommission,Votum | Medizinische Fakultät Mannheim, Forschungsgebäude, Haus 42 - Ebene 3 <br> Positives Votum der Ethikkommission 
Relevante Policies (falls vorhanden) | Research Data Policy:Richtlinien für das Management von Forschungsdaten<br>Z.B. DIZ Geschäftsordnung/Nutzungsordnung
Zu beachtende Vorgaben von Dritten, optional |  Das Projekt erfolgt ohne die Unterstützung Dritter
Geplantes Publikationsdatum / Zeitraum der Datenpublikation | 18.02.2024
Geplante Kosten (falls Kosten nicht durch Dritte getragen werden, z.B. für Datenmanagement (FAIRe Daten), Archivierung) |  
Datum der Erstellung/Änderung DMP, Version | 17-01-2024 Version 1.0 (Erstellung) <br> 24-01-2024 Version 1.1 (Integration in das Github Wiki)


# Datenmanagement<br> 
Zu den Verantwortlichkeiten der Datenmanager zählt die Organisation des Datenmanagements und der sicheren Speicherung und Langzeitarchivierung der generierten digitalen Forschungsdaten.  
Das Projekt ist so aufgebaut, damit es den FAIR-Kriterien entspricht. Das Akronym FAIR steht für Findable (Auffindbar), Accessible (Zugänglich), Interoperable (Interoperabel) und Reusable (Wiederverwendbar). Weitere Informationen dazu finden sich bei der [GO FAIR-Initiative](https://www.go-fair.org/)

## Datenerhebung <br>
Für unsere Forschungsfrage wurden die Daten für Krankenhäuser und Arztpraxen in dem US-County Massachusetts erhoben. Es wurden die medizinischen Daten der Patienten während der Covid-19 Pandemie 2020 abgefragt. Vor der Erhebung der Daten hat jeder Patient schriftlich sein Einveständnis zur Erfassung, Verarbeitung und Speicherung der Daten gegeben.  
Zusätzlich wurden frei verfügbare Bevölkerungsdaten verwendet.  

**Beschreibung der Forschungsdaten**<br>
Es handelt sich um Patientendaten bzw. frei verfügbare Bevölkerungsdaten. Damit die Daten keiner natürlichen Person zuzuordnen sind, werden keine Klarnamen erfasst sondern lediglich eine generierte Patienten-Id. Dadurch wird der US-Datenschutz und der Schutz der Perönlichkeitsrechte gewährleistet.<br>
Zur Beantwortung der Forschungsfrage wurden zunächst die Stammdaten der Patienten erfasst. Für diese Patienten wurden unter anderem die Besuche in medizinischen Einrichtungen, die dortigen Behandlungen und Diagnosen und relevante Laborwerte erfasst. Die erfassten Daten wurden, sofern möglich, nach gängigen Codierungssysteme vereinheitlicht. In den vorliegenden Datensätzen vor allem SNOMED, SNOMED-CT und LOINC. Eine ausführliche Beschreibung der erhobenen Daten findet sich im Bereich [Data Dictonary](https://github.com/Fuenfgeld/DMA2024TeamA/wiki/Data-Dictionary).  

**Maßnahmen zur Qualitätssicherung**<br>
Die Qualität der Daten wird auf Plausibilität überprüft. Während der Verarbeitung werden die Daten auf die relevanten Datensätze begrenzt und diese bereinigt. Dabei werden beispielsweise Datensätze herausgefiltert, bei denen das Todesdatum der Patienten vor dem ersten Auftreten des Coronavirus liegt. Eine ausführliche Beschreibung der Prozesse findet sich im Bereich 'Transformation' des [ETL-Prozess](https://github.com/Fuenfgeld/DMA2024TeamA/wiki/ETL%E2%80%90Prozess)


## Datenspeicherung und Datenzugriff

**Datenorganisation inklusive Versionierung**<br>
Die Quelldaten liegen gesammelt in einem Ordner vor und werden gemeinsam veröffentlicht. Jede Datei ist nach den Angaben im [Data Dictonary](https://github.com/Fuenfgeld/DMA2024TeamA/wiki/Data-Dictionary) benannt. Mit einer eindeutigen Benennung der Dateien werden die Auffindbarkeit der Daten und damit auch deren Nachnutzbarkeit verbessert (**F**AI**R**).

Die Daten liegen im csv Format vor. Generierte Daten werden ebenfalls als csv oder als SQL-Datenbank gespeichert. Die [Skripte](https://github.com/Fuenfgeld/DMA2024TeamA/tree/main/Skripte) des ETL-Prozess werden mit der frei verfügbaren Sprache Python und den zugehörigen Packeten durchgeführt. Der Code aller Verarbeitungschritte ist in GitHub öffentlich zu finden.  
Da für keine der Datenformate und Skripte eine proprietäre Software benötigt wird, ist die Interoperabilität gegeben (FA**I**R). 

**Zugriffssicherheit**<br>
Als medizinische und damit persönlich sensiblen Daten, unterliegen die Daten strengen Datenschutzrichtlinien. Nur durch sorgfältige Anonymisierung der Patienten können die Daten und Ergebnisse einem breiteren Publikum zugänglich gemacht werden. Für diese Zwecke wurde ebenfalls eine [Datenschutz-Folgeabschätzung](https://github.com/Fuenfgeld/DMA2024TeamA/wiki/Datenschutz%E2%80%90Folgenabsch%C3%A4tzung) erstellt.  
Damit entspricht der Datensatz den F**A**IR- Prinzipen in Bezug auf die Zugänglichkeit.  

## Datenverarbeitung (inkl. Speicherung und Backup)  
Verarbeitungsschritte der Rohdaten und Datenanalyse: Transkription, Bereinigung, Anonymisierung. Die statistische Analyse erfolgt mit Python (Matplot.lib, pandas, numpy) und SQL in Google ColabBook <br>
 
Die Bearbeitung der Daten erfolgt nach Transformation in einer SQL Datenbank/ Data Warehouse um die Rohdaten nicht zu verändern. 
Die Daten werden in Form einer Datenbank aufbewahrt und im GitHub Repository verfügbar gemacht.

**Verarbeitungsschritte der Rohdaten und Datenanalyse**<br>
Die synthetischen Daten werden aus [Synthea](https://github.com/synthetichealth/synthea) heruntergeladen und in einem shared Space gespeichert. Der Ordner ist nur für die Projektforscher einsehbar, da die Daten noch nicht anonymisiert sind. 
Aus den Daten wird eine [SQL Datenbank](https://github.com/Fuenfgeld/DMA2024TeamA/blob/main/Skripte/1_Load%20source%20date%20in%20SQL%20DB.ipynb) erstellt. 
Die Verarbeitung der Daten wird in einem [Data Warehouse](https://github.com/Fuenfgeld/DMA2024TeamA/blob/main/Skripte/2_Extract%20from%20source%20DB%20into%20DWH.ipynb) stattfinden um die Rohdaten nicht zu beschädigen und weiteren Usern Zugriff auf die Datenbank zu gewähren. 
Auf Basis des Data Warehouse können [SQL-Abfragen](https://github.com/Fuenfgeld/DMA2024TeamA/blob/main/Skripte/3_Basic%20SQL%20request%20with%20Panda%20in%20DWH.ipynb) gestellt werden. 
Auf Basis des [Sternschemas](https://github.com/Fuenfgeld/DMA2024TeamA/wiki/Sternschema) kann das [Factsheet](https://github.com/Fuenfgeld/DMA2024TeamA/blob/main/Skripte/4_create_factsheet.ipynb) erstellt werden. Das Factsheet beinhaltet zwar im gewissen Maße Redundanzen, die aber zugunsten der Rechengeschwindigkeit (Vermeidung von zu vielen Joins) in Kauf genommen wird. 


Transkription: <br> 
Bereinigung: <br> Die Daten werden im Hinblick auf Plausibilität bereinigt. Konkret bedeutet dies, dass Patienten, bei denen das Todesdatum vor dem ersten Auftreten des Coronavirus liegt, aus der Analyse ausgeschlossen werden (patients.deathdate). Ebenso werden Encounter, die nach dem Todesdatum des Patienten stattfanden, ebenfalls aus der Analyse ausgeschlossen (encounters).<br> 

Anonymisierung: <br> Es handelt sich um synthetische Daten, die nicht anonymisiert werden müssen. Die Synthea Daten enthalten dennoch eine Patienten ID als Primärschlüssel. Um die Anonymisierung wie bei echten Daten sicherzustellen wird die Patiententabelle, welche den Primärschlüssel mit Namen und Adresse des Patienten verknüpft, getrennt von den anderen Daten aufbewahrt. <br>

Auswertung: <br> Die statistische Analyse erfolgt mithilfe von Python und seinen Erweiterungsmodulen wie Matplot.lib, pandas, numpy und SQL-Anfragen im Google ColabBook

Einzelne Bearbeitungsschritte werden über [GitHub](https://github.com/Fuenfgeld/DMA2024TeamA ) dokumentiert, kommentiert und gesichert. 

![image (1)](https://github.com/Fuenfgeld/DMA2024TeamA/assets/156669315/9c816184-bad6-48bf-b2dd-b6eb0bc86fcb)  

Speicherung und Backup werden während der Projektlaufzeit durch alle Studienleiter sichergestellt. Das Backup erfolgt kontinuierlich auf dem bereitgestellten Server und extern einmal wöchentlich.

**Technische und organisatorische Schutzmaßnahmen der Daten**<br>
Da es sich um synthetische Daten handelt, unterliegen sie keinem Datenschutz. Dennoch können die geschriebenen Skripte auch auf echte Daten mit gleicher Struktur angewandt werden. Dann müssen technische und organisatorische Datenschutzmechanismen wie Verschlüsselung, Passwortschutz und Firewall greifen. Für die Beschreibung des Rechtemanagements ist eine Beratung durch die IT Abteilung ratsam. 

**Langzeitarchivierung**<br>

Wie in den Regeln zur guten wissenschaftlichen Praxis der deutschen Forschungsgesellschaft vorgesehen, werden die Forschungsdaten und der Code für deren Auswertung mindestens 10 Jahre archiviert. Die Langzeitarchivierung erfolgt über [GitHub Repository](https://github.com/Fuenfgeld/DMA2024TeamA). Zusätzlich werden die Projektergebnisse und alle relevanten Forschungsdaten für 10 Jahre verschlüsselt auf einer externen Festplatte abgelegt
Die zu erwartende Gesamtgröße beträgt maximal 20 GB.<br>
Zusätzlich werden alle Daten intern in einem shared Space mit Identitätskontrolle abgelegt.

## Datendokumentation und Metadaten erstellen <br>
Eine Dokumentation der Forschungsdaten und damit verbundenen Metadaten für die (Roh-) Datensätze, der Transformationen sowie der Ergebnisse wird angefertigt und im [GitHub Repository](https://github.com/Fuenfgeld/DMA2024TeamA/wiki) gespeichert. 
Eine gute [Metadatenorganisation](https://github.com/Fuenfgeld/DMA2024TeamA/wiki/Datenstruktur) sorgt für eine bessere Nachnutzbarkeit der Daten, da diese besser in den Kontext eingeordnet werden können (FAI**R**).  

Eine zusätzliche Dokumentation der Forschungsdaten erfolgt über Schlagwörter nach fachspezifischen _Thesauri xy_

Folgende Dateien werden erstellt unter Beschreibung der benutzten Datenelemente und Formate und Metadaten:

**Auflistung aller generierten relevanten (Roh-) Datensätze**
Die relevanten Dateien werden in einem [Sternschema](https://github.com/Fuenfgeld/DMA2024TeamA/wiki/Sternschema) übersichtlich dargestellt.

**Auflistung aller relevanten Methoden und Programme**<br>
* Google ColabBook 
* Python mit seinen Erweiterungsmodulen (inkl. verwendeten Versionen)
> Python 3.10.12  
> Pandas:  1.5.3  
> Numpy:  1.25.2  
> sqlite3:  2.6.0  
> seaborn:  0.13.1  
> matplotlib:  3.7.1  
> Folium:  0.14.0  
* SQL als Anfragesprache  

**Auflistung der Ergebnisdateien**<br>
- SQL Datenbank 

## Publikation, Verfügbarmachung der Daten <br>
Die synthetischen Daten sind bereits öffentlich verfügbar unter [GitHub Synthea](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary#patients)
Zusammengestellte Bevölkerungsdaten aus [World Population Review](https://worldpopulationreview.com/states/massachusetts/counties) werden im Repository zur Verfügung gestellt. Die erstellte Datenbank, auf welcher Analysen und Auswertungen durchgeführt wurden, wird ebenfalls im Repository abgelegt. Synthetische Daten sind künstlich und unterliegen deshalb keinen Datenschutzgesetzen. Die Verfügbarmachung und Bereitstellung der Daten erfolgt über das Repositorium von GitHub (**FA**I**R**)


## Urheberrechte
Liegen bei den contributors von synthea Copyright 2017-2023 The MITRE Corporation
Licensed under the Apache License, Version 2.0 <br>
<img src="https://lh7-eu.googleusercontent.com/LfB5_fn5LL75cPM6AdC_OWUWNkUGgW4ZuKh2B2LhDGW2vmNFtb2TmsU6ljS1j_WJ9gjN-7IkTsk0YEsFMrHkoC3gxRN3CJ4YRpTOf95tsvC2AXJgjVGLP7IaboQZ339rFVjXnNY6s21KKEv8YziFGSo" width="196" height="80" style="margin-left:0px;margin-top:0px;" />

<img src="https://lh7-eu.googleusercontent.com/HdUwviQIuaLxSnlJC9D4OwaJqBMv8HpbcIoMCHkXrFecu0KGdwoIooPyxlgmYX6lrwfKhN4-d2HOTzyZ1z2IG5knD7_cu7goHTInHx4dp5c8F8DR14HQPg6wwudDAlguJeRanomDLuyZLWr-il1KbTI" />

Lizenztyp: Creative Commons CC BY Lizenz.


## Projekt
**Projektbeschreibung mit Datensatzbeschreibung**<br>
Im geplanten Projekt soll die Wahrscheinlichkeit an Covid-19 zu erkranken, retrospektiv auf Basis von synthetischen Daten untersucht werden. Ein besonderes Augenmerk soll dabei auf den Wohnort der Patienten gelegt werden. Zu diesem Zweck werden wir auf die Bevölkerungszahlen der Counties von Massachusetts zurückgreifen, welche unter [World Population Review](https://worldpopulationreview.com/states/massachusetts/counties) bereitgestellt wurden.

**Projektlaufzeit**<br>
Das Projekt beginnt am 2024-01-08 und läuft bis zum 2024-02-22. Die Datenerhebung für das eigenfinanzierte Projekt ist bereits abgeschlossen. Das Projekt findet unter der Supervision des Master BIDS Programms statt. 




**Relevante Policies**<br>
Bei der Nutzung und Verarbeitung von Daten ist immer auf Research Data Policy:
Richtlinien für das Management von Forschungsdaten
Z.B. DIZ Geschäftsordnung/Nutzungsordnung
Weitere Vorgaben von Dritten sind nicht zu beachten.





