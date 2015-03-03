## Import Lautlabor  - Teil 2 - individuals

### In der excel-Tabelle (Register audio files individuals.xlsx) vorhandene Spalten und ihre Zuordnung im Import Wizard (DWB Version 3.0.7.7)  



_tape no._ (laufende Nummer des Bandes, dreistellig)    
--> Specimen/Accession/AccessionNumber (als decisive markiert, mit Pre.: SLA- (für Soundlabor))  


_take no._ (Nr. des Takes auf dem Band, dreistellig)  
--> Specimen/Accession/AccessionNumber (addiert, mit Pre.: -)  
  

          Format für AccessionNumber: SLA-001-003  (SLA- tape no. - take no.)


_genus_  
--> Identification 1.1/Taxonomic name (nicht decisive)  
  

_species_  
--> Identification 1.1/Taxonomic name (addiert, nicht decisive, mit Pre.: Leerzeichen)  


_sex_  
--> Organism 1/Gender (nicht decisive)  


_age class/age_  
--> Organism 1/Life stage (nicht decisive)  


_individual (name)_  
--> Identification 1.1/Notes (nicht decisive; mit Pre.: "personal name: ")  



_recorder type_  
--> Method 1/Parameter1.4/ **ParameterValue** (nicht decisive)  
-->       _zusätzlich_: Method 1/Parameter 1.4/ **ParameterID**: For all "Sound data (Gathering): Recorder Type"  (als decisive markiert)  


_microphone type_  
--> Method 1/Parameter1.5/ **ParameterValue** (nicht decisive)  
-->       _zusätzlich_: Method 1/Parameter 1.5/ **ParameterID**: For all "Sound data (Gathering): Microphone Type"  (als decisive markiert)  




_background noise_  
--> Method 1/Parameter1.18/ **ParameterValue** (nicht decisive; mit Transformation: Translation 0 -> no, 1 -> low, 2 -> medium, 3 -> high)  
-->       _zusätzlich_: Method 1/Parameter 1.18/ **ParameterID**: For all "Sound data (Gathering): Background noise"  (als decisive markiert)  



_**weitere Einstellungen:**_  

-  Attachment: als "" markiert  
-  Merging: alles auf "Insert"  
-  Project 1: ProjectID: "For all: Amibio oder ZFMK-Test" (als decisive markiert)  
-  Identification 1.1/IdentificationSequence: "For all: 1" (als decisive markiert)  
-  Organism 1/Taxonomic Group: "For all: animal" (als decisive markiert)  
-  Organism 1/OnlyObserved: "For all: angehakt" (nicht decisive)  





