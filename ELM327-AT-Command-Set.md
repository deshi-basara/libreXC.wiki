https://www.sparkfun.com/datasheets/Widgets/ELM327_AT_Commands.pdf

General Commands

* **@1** - display device description

* **@2** - display the device identifier  

* **@3** - store the device identifier

* **<CR>** - repeat last command

* **BRD hh** try baud rate divisor hh

* **BRT hh** set baud rate handshake timeout

* **D** set all to defaults 

OBD Commands

* **AL** - Allow Long (<7 Byte) messages
* **AR** - automatic receive
* **AT0** - Adaptive Timing Off

Voltage

* **CV dddd** Calibrate the Voltage to dd.dd volts
* **CV 0000** Restore CV value to factory setting

