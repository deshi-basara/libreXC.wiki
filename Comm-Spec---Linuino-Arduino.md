**Von Linuino zu Arduino:**

`|START(0x11)|CMD|VALUE|CHECK|END(0x22)|`

CMD  

1: reset 
 
2: available_pids  

3: read_all  

4: read_pid  

5: read_car  

6: read_dtc  

7: delete_dtc


***
Alte Version:

Zur Kommunikation zwischen Linuino und Arduino wird die Arduino Bridge-Library verwendet.

Bsp.: `Bridge.put("reset",0); `

Befehl reset mit dem Parameter `0`;

## Liste der Befehle

### reset

Request:

**reset** - OBD2UART Reset

Responses: 

**reset**, OK - Reboot complete, Communication with car established

**reset**, OBD_Error - Communication with Car failed

**reset**, Serial_Error - Communication with OBD2UART failed

***

### available_pids

Request:

**available_pids** - verfügbare pids auflisten

Responses:

**available_pids**, sPID1,sPID2, ... sPIDn - Liste mit verfügbaren PIDs (hex)

**availale_pids**, Error - Fehler beim ermitteln der verfügbaren PIDs

***

### read_all

Request:

**read_all** - werte aller verfügbaren pids lesen

Responses:

**read_all**, BEGIN - Start der PID-Ausgabe

**read_all**, (_pid_ , _unit_ , _value_) - Ausgabe eines PIDs-Wertetripels besetehend aus einer PID _pid_, der Einheit _unit_ und dem Wert _value_

**read_all**, END - Ende der PID-Ausgabe

**read_all**, ERROR - 

***

### read_pid

Request:

**read_pid, _myPID_** - Wert einer pid lesen

Response:

***

### read_car

Request:

**read_car** - Auslesen von Fahrzeuginformationen (z.B. VIN) 

Responses:

**read_car**, 
**read_car**, ERROR


***

### read_dtc

Request:

**read_dtc** - Alle DTCs (Fehler) im Fehlerspeicher auslesen

Response:



***

### delete_dtc

Request:

**delete_dtc** - Alle Fehler im Fehlerspeicher löschen

Responses:

**delete_dtc**, OK - Fehler erfolgreich gelöscht

**delete_dtc**, ERROR - Fehler konnten nicht gelöscht werden

***
Liste mit PIDs: https://en.wikipedia.org/wiki/OBD-II_PIDs