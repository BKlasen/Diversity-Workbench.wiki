## Import Niedere Arthropoden - Araneae

### In der excel-Tabelle vorhandene Spalten und ihre Zuordnung im Import Wizard (DWS Version 3.0.7.6):

_Catalog Nr._  
-->  AccessionNumber (Specimen/Accession und Part 1, jeweils als decisive markiert)

_Type status_  
--> Identification 1.1/TypeStatus (mit Transformation: Translation: HT,PT wird zu Holotype, Paratype)

_Reservierung_  
--> Specimen/DataWitholdingReason und Specimen/Notes/InternalNotes, jeweils nicht als decisive markiert

_Family  _
-->  Organism 1/Family Cache (nicht decisive)  
-->  Identification 1.1 (nicht decisive, als letzte Möglichkeit, wenn keine Artbestimmung vorliegt; mit Transformation: Filter: Import, if content in column 4 (Genus Name) = "blank"; aufpassen dass es blank ist und nicht ein Leerzeichen in die Abfrage eingesetzt wird) 

_Genus Name  _
--> Identification 1.1/TaxonomicName (als decisive markiert; mit Post.: Leerzeichen)

_Species Name  _
--> Identification 1.1/TaxonomicName (addiert, nicht decisive, mit Post.: Leerzeichen)

_Author  _
--> Identification 1.1/TaxonomicName (addiert, nicht decisive, mit Post.: Leerzeichen)

_Date descr.  _
--> Identification 1.1/TaxonomicName (addiert, nicht decisive, ohne Pre/Post) 

_Species revision  --> wird nicht importiert
 
_Determined by  _
--> Identification 1.1/Responsible/ResponsibleName (als decisive markiert)
_Date det.  _
--> Identification 1.1/Date/IdentificationDateSupplement (nicht als decisive markiert)
_Country  _
--> Event/CountryCache ((als decisive markiert)
_Admin.  _
--> Event/LocalityDescription (als decisive markiert, mit Post.: ,Leerzeichen)
_Locality  _
--> Event/LocalityDescription (addiert, ohne Pre/Post)

Lat und Long  
--> werden nicht importiert (alte Koordinaten, die in verschiedenen Formaten vorliegen, zum Import wurden die Spalten "Lat_dec" bzw. "Long_dec" eingefügt und über ein Script in Google refine in das WGS84-Format transformiert, bei Anwendung des Skriptes darauf achten, dass der Spaltenname exakt geschrieben ist)
Lat_dec  
--> Coordinates WGS84/Lat.(NS) (als decisive markiert)
Long_dec  
--> Coordinates WGS84/Long.(EW) (als decisive markiert) 
coord_uncertainty_flag  
--> Coordinates WGS84/LocationAccuracy (nicht decisive)
coord_info  
--> Coordinate WGS84/LocationNotes (nicht decisive)
Ecology  
--> Event/Notes (nicht decisive)
Altitude m  
--> Altitude (mNN)/Alt.from (als decisive markiert, mit Transformation: Schere, Position 1, Splitter - (Bindestrich), Seq. nach rechts)
--> Altitude (mNN)/Alt.to (nicht decisive, mit Transformation: Schere, Position 2, Splitter - (Bindestrich), Seq. nach rechts) 
Coll_Year  --> wird nicht importiert
Coll_date  
--> Event/Date and time/CollectionDateSupplement (nicht decisive)
Collector --> wird nicht importiert
Collectors  
--> Agent 1, Agent 2 und Agent 3 (jeweils als decisive markiert, mit Transformation: Schere, Position 1 (bzw. 2 und 3), Splitter / (Schrägstrich), Seq. nach rechts)
m  
--> Organism 1/LifeStage (addiert, nicht decisive, kein Pre/Post, mit Transformation: Filter: import fixed value "adult", if content in column 27(also m) ungleich "blank" AND if content in column 28 (also f) gleich "blank" AND if content in column 27 ungleich "0")  
--> Organism 1/Gender (nicht decisive, ohne Pre/Post)
    Organism 1/Gender (addiert, nicht decisive, Pre.: Leerzeichen, Transformation: Filter: Import fixed value "male", if content in column 27 ungleich "blank" AND if content in column 27 ungleich "0"
f 
j 
Anzahl 
Notes 
Gender

