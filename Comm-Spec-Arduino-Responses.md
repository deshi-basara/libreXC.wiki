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

### Fehlerfall

siehe Fehlerfall bei PID

## Fahrzeuginformations-Responses (Mode 9)

Diese Responses erfolgen auf das Command `read_car`. 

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

### Fehlerfall

siehe Fehlerfall bei PID