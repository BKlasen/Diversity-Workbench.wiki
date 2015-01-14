## Import Niedere Arthropoden - Araneae

### In der excel-Tabelle vorhandene Spalten und ihre Zuordnung im Import Wizard (DWS Version 3.0.7.6):
0. Catalog Nr. 
 -->  AccessionNumber (Specimen/Accession und Part 1, jeweils als decisive markiert)
1. Type status  
--> Identification 1.1/TypeStatus mit Transformation (Translation: HT,PT zu Holotype, Paratype)
2. Reservierung 
--> Specimen/DataWitholdingReason und Specimen/Notes/InternalNotes, jeweils nicht als decisive markiert
3. Family  
-->  Organism 1/Family Cache (nicht decisive) und Identification 1.1 (nicht decisive, als letzte Möglichkeit, wenn keine Artbestimmung vorliegt; mit Transformation (Filter): Import, if content in column 4 = blank; column 4 enthält Genus Name; aufpassen dass es blank ist und nicht ein Leerzeichen in die Abfrage eingesetzt wird) 
4. Genus Name 
5. Species Name 
* Author 
* Date descr. 
* _Species revision 
* Determined by 
* Date det. 
* Country 
* Admin. 
* Locality 
* Lat 
* Long 
* Lat_dec 
* Long_dec 
* coord_uncertainty_flag 
* coord_info 
* Ecology 
* Altitude m 
* Coll_Year 
* Coll_date 
* Collector 
* Collectors 
* m 
* f 
* j 
* Anzahl 
* Notes 
* Gender

