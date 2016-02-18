Der Arduino gibt JSON-Objekte an den Linuino zurück.

## Responses, die PIDs zurückgeben

### Erfolgsfall

`{
  "cmd" : "read_pid:23",
  "status" : "OK",
  "data": {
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
  } 
}`

### Fehlerfall

`{
  "cmd" : "read_pid:23",
  "status" : "ERROR" 
}`

## Responses, die DTCs zurückgeben

### Erfolgsfall - keine DTCs

`{
  "cmd" : "read_dtc",
  "status" : "NO_DTCs",
 }`

### Erfolgsfall - DTCs vorhanden

`{
  "cmd" : "read_dtc",
  "status" : "DTCs_PRESENT",
  "data" : {
      dtcs : [ "P0101" , "P0245", "P0133" ]
   }
 }`

### Fehlerfall

siehe Fehlerfall bei PID

## Responses, die Fahrzeuginformationen (Mode 9) zurückgeben

### Erfolgsfall


### Fehlerfall

siehe Fehlerfall bei PID