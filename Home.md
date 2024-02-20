# MAP‐Cov Projekt DMA2024TeamA
***

Willkommen zu unserem DMA2024TeamA wiki!

Dieses Projekt wurde im Rahmen des [Berufsbegleitender Online-Master „Biomedizinische Informatik und Data Science“](https://www.master-bids.hs-mannheim.de/) erstellt. 
Es zeigt die [Datenaufbereitung](https://github.com/Fuenfgeld/DMA2024TeamA/wiki/Datenmanagementplan#datenerhebung-), sowie die [Datenverarbeitung](https://github.com/Fuenfgeld/DMA2024TeamA/wiki/Datenmanagementplan#datenverarbeitung-inkl-speicherung-und-backup) und [Analysen](https://github.com/Fuenfgeld/DMA2024TeamA/wiki/Ergebnisse) von synthetische Patientendaten aus synthetischen Daten.

Dieses Projekt befasst sich mit der Wahrscheinlichkeit an Covid-19 zu erkranken, dabei soll ein besonderes Augenmerk auf den Wohnort der Patienten gelegt werden.

- Wie hängt die Bevölkerungsdichte mit dem Covid-19-Verlauf zusammen?
- Welcher Zusammenhang besteht zwischen Wohnort (an der Küste) und Beatmung während der Covid-19-Erkrankung?
- Über welche Parameter lässt sich ein schwerer COVID-19 Verlauf definieren? 

Durch die Beantwortung der letzten Forschungsfrage soll ein serverity Score etabliert werden, welcher auch zur Beantwortung der anderen beiden Fragen herangezogen werden soll. 

Mithilfe von Python und SQL Abfragen sollen die Forschungsfragen auf Basis der von [GitHub Synthea](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary) bereitgestellten Daten analysiert werden. 
Zu diesem Zweck werden die Daten extrahiert und in einer Datenbank abgelegt. 
Im nächsten Schritt wird ein [Data Warehouse](https://github.com/Fuenfgeld/DMA2024TeamA/blob/main/Skripte/2_Extract%20from%20source%20DB%20into%20DWH.ipynb) erstellt, auf das zugegriffen wird um ein Factsheet mit den Daten zu erstellen, die für weitergehende Analysen genutzt werden.
Begleitend wird ein [Datenmanagementplan](https://github.com/Fuenfgeld/DMA2024TeamA/wiki/Datenmanagementplan) geführt.

Das Team besteht aus [Jan-Erik Weixler](mailto:jan-erik.weixler@master-bids.de), [Christiane Vieweg](mailto:christiane.vieweg@master-bids.de), [Ute Mauer](mailto:ute.mauer@master-bids.de) und [Alissia Kuhl](mailto:alissia.kuhl@master-bids.de) und entwickelt unter der Anleitung von Maximilian Fünfgeld im Kurs Datenmanagement und Archivierung im Umfeld der Forschung im [Master BIDS Programm](https://www.master-bids.hs-mannheim.de/) der [Graduate School Rhein-Neckar](https://gsrn.de/studienangebote/biomedizinische-informatik-data-science/) in Zusammenarbeit mit der [Hochschule Mannheim](https://www.hs-mannheim.de/). 

