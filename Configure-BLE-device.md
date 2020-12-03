## Wiring:
Connect your FTDI to the BLE device:
* 3.3v -> 3.3v
* TX   -> RX
* RX   -> TX
* GND  -> GND

## Configuration
* Use the serial terminal application of your choice and connect to your ftdi by selecting the right COM port and the default baud rate (9600)
* Use AT+BAUD command to set the baud rate as per the hoverboard configuration ( e.g. AT+BAUD6 for 38400 bauds), using with CR and LF at end of line

Next time you configure your BLE device, you should connect with the new baud rate.
