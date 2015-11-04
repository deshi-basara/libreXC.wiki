https://www.sparkfun.com/datasheets/Widgets/ELM327_AT_Commands.pdf

General Commands

* **@1** - display device description
* **@2** - display the device identifier  
* **@3** - store the device identifier
* **<CR>** - repeat last command
* **BRD hh** - try baud rate divisor hh
* **BRT hh** - set baud rate handshake timeout
* **D** - set all to defaults 
* **E#** - echo settings 0 = off, 1 = on
* **FE** - forget events
* **I** - print the ID
* **L#** - linefeed 0 = off, 1 = on


OBD Commands

* **AL** - Allow Long (<7 Byte) messages
* **AR** - automatic receive
* **AT #** - Adaptive Timing Control 0 = off, 1 = auto1, 2 = auto2
* **BD** - perform a buffer dump
* **BI** - bypass the initialization sequence
* **DP** - describe current protocol
* **DPN** - describe protocol by number
* **H#** - header control 0 = off, 1 = on


Voltage

* **CV dddd** Calibrate the Voltage to dd.dd volts
* **CV 0000** Restore CV value to factory setting

