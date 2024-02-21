Zur Unterstützung der Datenverarbeitung wurde ein so genannter ETL-Prozess etabliert. Dieser besteht im wesentlichen aus drei Schritten, welche zu einer Verbesserung der Datenqualität führen und die Daten für die Auswertung vorbereiten.  

# 1. Extraktion

Die Quelldaten liegen gesammelt in einer [SQL Datenbank](https://github.com/Fuenfgeld/DMA2024TeamA/blob/main/Skripte/1_Load%20source%20date%20in%20SQL%20DB.ipynb) vor. Für die Beantwortung der Forschungsfragen sind allerdings nicht alle Daten notwendig. Daher werden lediglich die relevanten Datensätze **extrahiert** und in ein Data Warehouse importiert.  
Das Data Warehouse bietet einige Vorteile im Vergliech zur Quelldatenbank. Auswertungen sollten sich immer auf einen feststehenden Datensatz beziehen. Da davon auszugehen ist, dass sich die Daten der Quelldatenbank noch aktualisieren oder erweitern, löst das Data Warehouse dieses Problem. Es arbeitet lediglich mit einer kopie der Daten zu einem bestimmen Zeitpunkt. Ein weiterer Vorteil ist, dass die nachfolgenden Schritte des ETL-Prozess die Daten anpassen. So können sich z.B. Datenformate ändern. Dies würde zu Eingabefehlern in der Quelldatenbank führen. Zuletzt ist das Data Warehouse eine einfache Möglichkeit, um die Performance der Quelldatenbank nicht durch die Prozesse zur Auswertung zu beeinflußen.  

# 2. Transformation

Aus den Rohdaten wurden relevante Daten herausgezogen und auf Redundanzen überprüft. Anschließend wurde ein geeignetes Datenschema ausgewählt. Wir haben ein [Sternschema](https://github.com/Fuenfgeld/DMA2024TeamA/wiki/Sternschema) erstellt, welches aus einer zentralen Fact-Tabelle und mehreren Dimensionstabellen besteht. 

Wir haben uns für dieses Modell entschieden, da es sehr flexibel ist und somit leicht erweiterbar ist. Weitere Dimensionstabellen können als weitere Strahlen eingefügt werden. Des weiteren ist es leicht zu versehen und anzuwenden, daher ist es für unsere eher einfachen Abfragen sehr hilfreich. 



![Sternschema MAPCOV (2)](https://github.com/Fuenfgeld/DMA2024TeamA/assets/156528651/29cb5ed5-f94d-46ce-ab7d-af4863d6cab5)


Die verschiedenen Daten werden in strukturierter oder unstrukturierter Form verwaltet bzw. zusammengeführt, damit über gezielte Abfragen Analysen erstellt werden, welche dann graphisch darstellbar sind. Abschließend wurde die Programmbibliothek Panda in Python erstellt.  
Transkription: <br> 
Bereinigung: <br> Die Daten werden im Hinblick auf Plausibilität bereinigt. Konkret bedeutet dies, dass Patienten, bei denen das Todesdatum vor dem ersten Auftreten des Coronavirus liegt, aus der Analyse ausgeschlossen werden (patients.deathdate). Ebenso werden Encounter, die nach dem Todesdatum des Patienten stattfanden, ebenfalls aus der Analyse ausgeschlossen (encounters).<br> 


# 3. Ladeprozess

Nach Auswahl der relevanten Daten wurden diese in das Data-Warehouse implementiert. 
Gezielte Abfragen in der Data-Warehouse Datenbank für die Analyse der Forschungsfragen ermöglichen die Visualisierung der Ergebnisse.



