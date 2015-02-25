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
-->       _zusätzlich_: Method 1/Parameter 1.1/ **ParameterID**: For all "Sound data (Gathering): take start" (als decisive markiert)   
--> Part 1/Notes (nicht decisive, mit Pre.: take start: + Leerzeichen)  


_take end [min:sec:msec]_  
--> Method 1/Parameter1.2/ **ParameterValue** (nicht decisive)  
-->       _zusätzlich_: Method 1/Parameter 1.2/ **ParameterID**: For all "Sound data (Gathering): take stop" (als decisive markiert)  
--> Part 1/Notes (nicht decisive, mit Pre.: take stop: + Leerzeichen)  


_tape type_  
--> Method 1/Parameter1.3/ **ParameterValue** (nicht decisive)  
-->       _zusätzlich_: Method 1/Parameter 1.3/ **ParameterID**: For all "Sound data (Gathering): Tape Type"  (als decisive markiert)  


_recorder type_  
--> Method 1/Parameter1.4/ **ParameterValue** (nicht decisive)  
-->       _zusätzlich_: Method 1/Parameter 1.4/ **ParameterID**: For all "Sound data (Gathering): Recorder Type"  (als decisive markiert)  


_microphone type_  
--> Method 1/Parameter1.5/ **ParameterValue** (nicht decisive)  
-->       _zusätzlich_: Method 1/Parameter 1.5/ **ParameterID**: For all "Sound data (Gathering): Microphone Type"  (als decisive markiert)  


_recordist_  
--> Agent 1/CollectorsName (als decisive markiert)  


_analog/digital_  
--> Method 1/Parameter1.6/ **ParameterValue** (nicht decisive)  
-->       _zusätzlich_: Method 1/Parameter 1.6/ **ParameterID**: For all "Sound data (Gathering): analog/digital"  (als decisive markiert)  


_original rec speed_  
--> Method 1/Parameter1.7/ **ParameterValue** (nicht decisive)  
-->       _zusätzlich_: Method 1/Parameter 1.7/ **ParameterID**: For all "Sound data (Gathering): Speed"  (als decisive markiert)  


_rec orig/copy/n-te copy_  
--> Method 1/Parameter1.8/ **ParameterValue** (nicht decisive)  
-->       _zusätzlich_: Method 1/Parameter 1./ **ParameterID**: For all "Sound data (Gathering): Origin"  (als decisive markiert)  


_input level set manual/auto_  
--> Method 1/Parameter1.9/ **ParameterValue** (nicht decisive)  
-->       _zusätzlich_: Method 1/Parameter 1.9/ **ParameterID**: For all "Sound data (Gathering): Input level set"  (als decisive markiert)  


_input level in take constant/changed_  
--> Method 1/Parameter1.10/ **ParameterValue** (nicht decisive)  
-->       _zusätzlich_: Method 1/Parameter 1.10/ **ParameterID**: For all "Sound data (Gathering): input level constant"  (als decisive markiert)  


_orig rec mono/stereo_  
--> Method 1/Parameter1.11/ **ParameterValue** (nicht decisive)  
-->       _zusätzlich_: Method 1/Parameter 1.11/ **ParameterID**: For all "Sound data (Gathering): Channel"  (als decisive markiert)  


_tracks recorded_  
--> Method 1/Parameter1.12/ **ParameterValue** (nicht decisive)  
-->       _zusätzlich_: Method 1/Parameter 1.12/ **ParameterID**: For all "Sound data (Gathering): Tracks"  (als decisive markiert)  


_file name_  
--> Part 1/Storage/StorageLocation (nicht decisive)  
         

_format_  
--> Method 1/Parameter1.13/ **ParameterValue** (nicht decisive)  
-->       _zusätzlich_: Method 1/Parameter 1.13/ **ParameterID**: For all "Sound data (Gathering): fileformat"  (als decisive markiert)  


_sampling rate_  
--> Method 1/Parameter1.14/ **ParameterValue** (nicht decisive)  
-->       _zusätzlich_: Method 1/Parameter 1.14/ **ParameterID**: For all "Sound data (Gathering): Samplingrate"  (als decisive markiert)  

_bitrate_  
--> Method 1/Parameter1.15/ **ParameterValue** (nicht decisive)  
-->       _zusätzlich_: Method 1/Parameter 1.15/ **ParameterID**: For all "Sound data (Gathering): Bitrate"  (als decisive markiert)  


_recording locality - Country_  
--> Event/CountryCache (als decisive markiert)  


_recording locality City/Locality_  
--> Event/LocalityDescription (nicht decisive)  


_recording date_  
--> Event/Date and Time/CollectionDateSupplement  (nicht decisive)  


_timeOfDay_  
--> Method 1/Parameter1.16/ **ParameterValue** (nicht decisive)  
-->       _zusätzlich_: Method 1/Parameter 1.16/ **ParameterID**: For all "Sound data (Gathering): timeOfDay"  (als decisive markiert)  


_weather during take_  
--> Method 1/Parameter1.17/ **ParameterValue** (nicht decisive)  
-->       _zusätzlich_: Method 1/Parameter 1.17/ **ParameterID**: For all "Sound data (Gathering): Weather"  (als decisive markiert)  


_background noise_  
--> Method 1/Parameter1.18/ **ParameterValue** (nicht decisive)  
-->       _zusätzlich_: Method 1/Parameter 1.18/ **ParameterID**: For all "Sound data (Gathering): Background noise"  (als decisive markiert)  


_recorded in-/outdoors_  
--> Method 1/Parameter1.19/ **ParameterValue** (nicht decisive)  
-->       _zusätzlich_: Method 1/Parameter 1.19/ **ParameterID**: For all "Sound data (Gathering): Recording framework conditions"  (als decisive markiert)  


_comments_  
--> Specimen/Notes/OriginalNotes (nicht decisive)  


_License_  


_Copyright_  


_Owner_  


_Creator_   


_Hardware_   


_Software_  


_Software Samplingrate_  


_Software Bitrate_  


_Personen Name gesperrt ?_  


_Datensatz gesperrt_  












_zusätzlich:_  


Part 1/Storage/CollectionID: "For all: ZFMK"  (nicht decisive)

