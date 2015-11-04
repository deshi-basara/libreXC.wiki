https://www.sparkfun.com/datasheets/Widgets/ELM327_AT_Commands.pdf

General Commands

* **@1** - display device description
* **@2** - display the device identifier  
* **@3** - store the device identifier
* **{carriage return}** - repeat last command
* **BRD hh** - try baud rate divisor hh
* **BRT hh** - set baud rate handshake timeout
* **D** - set all to defaults 
* **E#** - echo settings 0 = off, 1 = on
* **FE** - forget events
* **I** - print the ID
* **L#** - linefeed 0 = off, 1 = on
* **LP** - go to low power mode
* **M#** - memory 0 = off, 1 = on
* **RD** - read the stored dara
* **SD hh** - store data byte hh

OBD Commands

* **AL** - Allow Long (<7 Byte) messages
* **AR** - automatic receive
* **AT #** - Adaptive Timing Control 0 = off, 1 = auto1, 2 = auto2
* **BD** - perform a buffer dump
* **BI** - bypass the initialization sequence
* **DP** - describe current protocol
* **DPN** - describe protocol by number
* **H#** - header control 0 = off, 1 = on
* **MA** - monitor all
* **MR hh** - monitor for receiver = hh
* **MT hh** - monitor for transmitter = hh
* **NL** - Allow only normal Length messages
* **PC** - protocol close
* **R#** - responses 0 = off, 1 = on
* **RA hh** - set the receive address to hh


Voltage

* **CV dddd** - Calibrate the Voltage to dd.dd volts
* **CV 0000** - Restore CV value to factory setting
* **RV** - Read the Voltage
