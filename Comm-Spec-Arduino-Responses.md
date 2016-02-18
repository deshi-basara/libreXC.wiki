Der Arduino gibt JSON-Objekte an den Linuino zurück.

## PID responses (Mode 1)

Diese Responses erfolgen bei den Commands `read_pid(n)` und `read_all()`. 

### Erfolgsfall

```javascript
{
  "cmd" : "read_pid:23",
  "status" : "OK",
  "data": [
     {
       "pid": 23,
       "value": "1234.23",
       "unit": "kPa",
       "desc": "MAF Pressure"
     },
     {
       "pid": ...,
       "value": ...,
       "unit": ...,
       "desc": ...
     }
  ]
}
```

* `data` enthält ein oder mehr unbenannte Objekte, die jeweils eine PID repräsentieren. 

* `pid` enthält die ID als Integer
* `value` enthält den Wert als String
* `unit` enthält die Maßeinheit als String. Bei Werten ohne Einheit ist der String leer. Bei Werten mit mehreren Einheiten sind diese kommasepariert (`"kPa, V"`). Ist einer von mehreren Werten einheitenlos, wird die einheit durch `n/a` ausgedrückt.
* `desc` enthält die Beschreibung der PID

### Fehlerfall

```javascript
{
  "cmd" : "read_pid:23",
  "status" : "ERROR" 
}
```

## Available DTC list

### Erfolgsfall

```javascript
{
  "cmd" : "available_pids",
  "status" : "OK",
  "data" : [ 0, 5, 8, 17, 21, 32, 37 ] 
}
```

`data` enthält ein Integer-Array, welches die Zahlenwerte der unterstützten PIDs enthält.

### Fehlerfall 

siehe Fehlerfall bei PID

## DTC responses (Mode 4)

Diese Responses erfolgen auf das Kommando `read_dtc()`.

### Erfolgsfall - keine DTCs

```javascript
{
  "cmd" : "read_dtc",
  "status" : "NO_DTCs",
 }
```

### Erfolgsfall - DTCs vorhanden

```javascript
{
  "cmd" : "read_dtc",
  "status" : "DTCs_PRESENT",
  "data" : [ "P0101" , "P0245", "P0133" ]
   }
 }
```

`data` enthält ein Array aus Strings, welche die DTCs enthalten.

### Fehlerfall

siehe Fehlerfall bei PID

## Fahrzeuginformations-Responses (Mode 9)

Diese Responses erfolgen auf das Command `read_car()`. 

### Erfolgsfall

```javascript
{
  "cmd" : "read_car",  
  "status" : "OK",  
  "data" : {  
      "vin" : "WAUZZZ8PX0123456",  
      "ecu" : "Bosch Motronic 7.5",  
      "voltage" : 12.8  
   }
 }
```

* **vin** - Vehicle Identification Number (dt. Fahrgestellnummer)
* **ecu** - Beschreibung der ECU (dt. Motorsteuereinheit) mit Hersteller- und Modellangabe 
* **voltage** - Gemessene Bordspannung (Dieser "Sensorwert" wird nicht über eine PID ausgegeben, weil man ihn direkt an der OBD-Buchse lesen kann)

### Fehlerfall

siehe Fehlerfall bei PID