Die Kommunikation erfolgt via Websocket. Befehle werden mit `<CR>` abgeschlossen.

## Datenausgabe

**read_car()** - Fahrzeuginformationen (z.B. VIN) auslesen

**available_pids()** - Verfügbare pids auflisten

**read_all()** - Werte aller verfügbaren PIDs lesen

**read_pid( _myPID_ )** - Wert der PID _myPID_ lesen. myPID: hex int

**available_logs()** - Liste aller vorhandenen Log-Files zeigen

**read_log( _myLog_ )** - Alle Werte aus dem Log mit dem Index _myLog_ ausgeben. myLog: dec int

## Fehlerspeicher

**read_dtc()** - Fehlerspeicher auslesen

**delete_dtc()** - Alle Fehler im Fehlerspeicher löschen


## Sonstiges

**help()** - Ausgabe der verfügbaren Befehle

**reset()** - OBD2UART reset