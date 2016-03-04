**Aufbau einer Nachricht:**

`|START(0x11)|CMD|VALUE|CHECK|END(0x22)|`

**CMD-Byte:**

`1`: `reset`  
`2`: `available_pids`  
`3`: `read_all`  
`4`: `read_pid`  
`5`: `read_car`  
`6`: `read_dtc`  
`7`: `delete_dtc`