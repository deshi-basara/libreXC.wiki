Der Arduino gibt JSON-Objekte an den Linuino zurück.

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