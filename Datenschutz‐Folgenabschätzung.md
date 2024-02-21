## Projektname bzw. DV-Verfahren/DV-Anwendung

**MAP-Cov Projekt**

## Kurzbeschreibung des Projektes

Dieses Projekt wurde im Rahmen des [Berufsbegleitender Online-Master „Biomedizinische Informatik und Data Science“](https://www.master-bids.hs-mannheim.de/) erstellt. Es zeigt die Datenaufbereitung, sowie die Datenverarbeitung und Analysen von synthetische Patienten Daten aus synthetischen Daten.

Im geplanten Projekt soll die Wahrscheinlichkeit an Covid-19 zu erkranken, retrospektiv auf Basis von synthetischen Daten untersucht werden. Ein besonderes Augenmerk soll dabei auf den Wohnort der Patienten gelegt werden. Zu diesem Zweck werden wir auf die Bevölkerungszahlen der Counties von Massachusetts zurückgreifen, welche unter [World Population Review](https://worldpopulationreview.com/states/massachusetts/counties) bereitgestellt wurden. Obwohl es sich um synthetische Daten handelt, werden wir die Daten so behandeln, wie auch mit sensitiven Patientendaten umgegangen wird.



## Personenbezogene Daten

Es wurden personenbezogene Daten wie: Name, Geburtstag, Geburtstag, Todestag, Ausweisnummer, Geburtsort, vollständige Adresse, ausstehende und bezahlte Kosten, Behandlungspläne, Symptome, Impfstatus, Arzneimitteleinnahme und Labor sowie einige Vitalwerte verwendet. 

**Anonymisierung**

Da es sich um synthetische Daten handelt, müssen die Daten nicht anonymisiert werden. Die Synthea Daten enthalten dennoch eine Patienten ID als Primärschlüssel. Um die Anonymisierung wie bei echten Daten sicherzustellen, wird die Patiententabelle, welche den Primärschlüssel mit Namen und Adresse des Patienten verknüpft, getrennt von den anderen Daten aufbewahrt.


## Risiken

Mögliche Risiken sind unter anderem Datenverlust und Datenmissbrauch. 
So können zum Beispiel durch einen Angriff Daten verloren gehen und das Projekt verzögern oder sogar gefährden.
Die Daten können auch für illegale Aktivitäten, wie Identitätsdiebstahl missbraucht werden.
Es besteht somit ein allgemeines Risiko auf Datenverlust.




**Risikoanalyse**
Die Risikoanalyse ist eine wichtiger Teil der Datenschutz‐Folgenabschätzung, da die Maßnahme von dem "Risiko-Level" abhängt, also von der Höhe des möglichen Schadens für diese Personen. 

Laut Risikoanalyse der [Offizielle Webseite der BayLDA](https://www.lda.bayern.de/de/index.html) kann der Risikograd als normal eingestuft werden. 


![image](https://github.com/Fuenfgeld/DMA2024TeamA/assets/156528651/aaf469bb-9f91-442a-b2bc-d3aee9f54f04)




**Schutzmaßnahmen**

Die von uns verwendeten Daten, sind ausschließlich synthetische Daten und werden durch [GitHub Synthea](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary) bereitgestellt. Diese stellen auch sicher, dass keine Patienten-ID realen Personen zugeordnet werden kann. 
Bei Synthetische Daten müssen keine Schutzmaßnahmen durchgeführt werden. 

Es gibt allerdings eine Vielzahl an Möglichkeiten die Daten vor Risiken zu schützen.
Eine einfache Möglichkeit, wäre mittels der Hash-Funktion eine Pseudonymisierung durchzuführen. 
Mit einer zusätzlichen Clusterung der Patientenwohnorte, ist keine Zuordnung der Patienten mehr möglich.


Die [Zugriffssicherung](https://github.com/Fuenfgeld/DMA2024TeamA/wiki/Datenmanagementplan#datenspeicherung-und-datenzugriff) wurde des weiteren im Datenmanagementplan beschrieben.
