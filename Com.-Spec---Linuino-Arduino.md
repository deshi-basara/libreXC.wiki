Zur Kommunikation zwischen Linuino und Arduino wird die Arduino Bridge-Library verwendet.

Bsp.: `Bridge.put("reset",0); `

Befehl reset mit dem Parameter `0`;

### Befehle Linuino an Arduino

Request:

**reset** - OBD2UART Reset

Responses: 

**reset**, OK - Reboot complete, Communication with car established

**reset**, OBD_Error - Communication with Car failed

**reset**, Serial_Error - Communication with OBD2UART failed

Request:

**available_pids** - verfügbare pids auflisten

Responses:

**available_pids**, sPID1,sPID2, ... sPIDn - Liste mit verfügbaren PIDs (hex)

**availale_pids**, Error - Fehler beim ermitteln der verfügbaren PIDs


**read_all** - werte aller verfügbaren pids lesen

**read_pid, _myPID_** - Wert einer pid lesen

**read_car** - vin etc - 

**read_dtc** - fehlerspeicher auslesen

**delete_dtc** - fehlerspeicher löschen


***
Liste mit PIDs: https://en.wikipedia.org/wiki/OBD-II_PIDs