Hinweise und Anmerkungen zum Umgang und Schemaerstellung mit DWB und zum Umgang mit Google refine

- nicht ein Schema für eine ältere Version und eine größere Tabelle als Basis nehmen. Dies führt zu Fehlermeldungen und Abstürzen. Es werden Spalten angesprochen, die nicht mehr vorhanden sind, auch wenn sie im neuen Schema nicht ausgewählt sind.  

- bei Transformation jede Translation _einzeln_ speichern, sonst sind sie nicht gespeichert

- wenn man Daten "attachen" möchte und dies über die AccessionNumber verbindet, kann man manchmal die AccessionNumber nicht angeben (wird nicht gespeichert). Dann sollte man zuerst unter "Attachment" "Import as new data" anklicken, dann die AccessionNumber angeben und danach bei "Attachment" wieder auf "Specimen/AccessionNumber" stellen. Dann wird die angegebene AccessionNumber angenommen und die Spalten gefunden.  

- die AccessionNumber darf beim "attachen" weiterer Daten nicht aus mehreren Spalten zusammengesetzt sein und kein Prefix enthalten

