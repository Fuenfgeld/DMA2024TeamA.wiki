# 1. Extraktion

Es wurden Rohdaten aus verschiedenen Datenquellen herangezogen und zunächst in ein [ER-Modell](https://github.com/Fuenfgeld/DMA2024TeamA/wiki/ER%E2%80%90Modell) gebracht. 
Aus den Rohdaten wurden relevante Daten herausgezogen und auf Redundanzen überprüft. Anschließend wurde ein geeignetes Datenschema ausgewählt. Wir haben uns auf das Sternschema entschieden, welches aus einer zentralen Fact-Tabelle und mehreren Dimensionstabellen besteht. 

Wir haben uns für dieses Modell entschieden, da es sehr flexibel ist und somit leicht erweiterbar ist. Weitere Dimensionstabellen können als weitere Strahlen eingefügt werden. Des weiteren ist es leicht zu versehen und anzuwenden, daher ist es für unsere eher einfachen Abfragen sehr hilfreich. 

![Sternschema MAPCOV](https://github.com/Fuenfgeld/DMA2024TeamA/assets/156528651/d68dc5df-097f-430f-88c3-466c5db4b3a5)


PATIENTS_ID | Herkunft
-- | --
Id | patients_INFO_Id
BIRTHDATE | patients_INFO_BIRTHDATE
DEATHDATE | patients_INFO_DEATHDATE
GENDER | patients_INFO_GENDER
COUNTY | patients_INFO_COUNTY
LAT | patients_INFO_LAT
LON | patients_INFO_LON




COUNTY_ID | Herkunft
-- | --
DENSITY_per_sqm | county_info_DENSITY_per_sqm
SEASIDE | county_info_SEASIDE




CONDITIONS_ID | Herkunft
-- | --
stdt_covid | conditions_INFO_START (Filter: 'COVID19')
endt_covid | conditions_INFO_STOP (Filter: 'COVID19')
AGE_Covid | Neu: Berechnet aus BIRTHDATE und stdt_covid


SEVID_ID | Herkunft | Filter
-- | -- | --
Ventilation | procedures_INFO_DESCRIPTION | Filter nach 'Mechanical ventilator (physical object)'; Gruppiert nach 'Patient'
Medications | medications_info_REASONDESCRIPTION | Filter nach 'COVID-19'; Gruppiert nach 'Patient'
inpatient | encounters_info_ENCOUNTERCLASS | Filter nach 'inpatient'; Gruppiert nach 'Patient'
Disorder | conditions_INFO_DESCRIPTION | Filter nach 'Disorder'; Gruppiert nach 'Patient'
Death | Neu: Grundlage DEATHDATE |


# 2. Transformation

Die verschiedenen Daten werden in strukturierter oder unstrukturierter Form verwaltet bzw. zusammengeführt, damit über gezielte Abfragen Analysen erstellt werden, welche dann graphisch darstellbar sind. Abschließend wurde die Programmbibliothek Panda in Python erstellt. 



# 3. Loading

