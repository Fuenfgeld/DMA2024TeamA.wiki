# 1. Extraktion

Es wurden Rohdaten aus verschiedenen Datenquellen herangezogen und zunächst in ein [ER-Modell](https://github.com/Fuenfgeld/DMA2024TeamA/wiki/ER%E2%80%90Modell) gebracht. 
Aus den Rohdaten wurden relevante Daten herausgezogen und auf Redundanzen überprüft. Anschließend wurde ein geeignetes Datenschema ausgewählt. Wir haben uns auf das Sternschema entschieden, welches aus einer zentralen Fact-Tabelle und mehreren Dimensionstabellen besteht. 

Wir haben uns für dieses Modell entschieden, da es sehr flexibel ist und somit leicht erweiterbar ist. Weitere Dimensionstabellen können als weitere Strahlen eingefügt werden. Des weiteren ist es leicht zu versehen und anzuwenden, daher ist es für unsere eher einfachen Abfragen sehr hilfreich. 

![Sternschema MAPCOV](https://github.com/Fuenfgeld/DMA2024TeamA/assets/156528651/2a7fe196-5c9f-4e77-9589-9d05e17b435e)

Die Ursprungstabelle der Dimensionstabellen entsprechen bis auf SEVIC Score den Namen der Tabellen.
Die Daten aus der Sevid Score-Tabelle kommen ursprünglich aus folgenden Tabellen:
* ventilation 

    -> Ursprungstabelle = devices

    -> Ursprungsspalte = description

* medication

    -> Ursprungstabelle = 

    -> Ursprungsspalte = 

* inpationt

    -> Ursprungstabelle = 

    -> Ursprungsspalte = 

* disorder

    -> Ursprungstabelle = 

    -> Ursprungsspalte = 

* death

    -> Ursprungstabelle = patients

    -> Ursprungsspalte = deathdate


# 2. Transformation

# 3. Loading