## Import Lautlabor  

Bei der Digitalisierung der Bänder werden die Daten in zwei Excel-Tabellen aufgenommen:  
- "Register audio files takes.xlsx"    (allg. Daten zu den Bändern, der Aufnahmesituation und-ort, des technischen Equipments, etc.)  
- "Register audio files individuals.xlsx" (spezielle Daten zu einzelnen Individuen)  

### In der excel-Tabelle (Register audio files takes.xlsx) vorhandene Spalten und ihre Zuordnung im Import Wizard (DWB Version 3.0.7.7)  

_tape no._ (laufende Nummer des Bandes, dreistellig)    
--> Specimen/Accession/AccessionNumber (als decisive markiert, mit Pre.: SLA (für Soundlabor) + Leerzeichen  
--> Part 1/AccessionNumber (als decisive markiert, mit Pre.: SLA + Leerzeichen)  
--> Part 1/Notes (nicht decisive, mit Pre.: "ZFMK audio file no.:"  + Leerzeichen)  

_take no._ (Nr. des Takes auf dem Band, dreistellig)  
--> Specimen/Accession/AccessionNumber (addiert, mit Pre.: Leerzeichen + / + Leerzeichen)  
--> Part 1/AccessionNumber (addiert, mit Pre.: Leerzeichen + / + Leerzeichen)  
--> Part 1/Notes (nicht decisive, mit Pre.: "take no.:" + Leerzeichen)  



_prior tape identification_  
--> Specimen/Depositor/DepositorsAccessionNumber (als decisive markiert)  


_take start [min:sec:msec]_  
--> Method 1/Parameter1.1/ **ParameterValue** (nicht decisive)  
-->       zusätzlich: Parameter 1.1/ **ParameterID**: For all "Sound data (Gathering): take start"  
--> Part 1/Notes (nicht decisive, mit Pre.: take start: + Leerzeichen)  


_take stop [min:sec:msec]_  
--> Part 1/Notes (nicht decisive, mit Pre.: take stop: + Leerzeichen)  
