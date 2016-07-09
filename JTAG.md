JTAG is available on the AUG-SL01 smart lock. It is highly recommended prior to altering the locks firmware, or working on this project to backup your device's factory firmware. This will allow you to unbrick your lock's main MCU if something goes awry. I believe it will also let you unbrick the Bluetooth chip as well, but fortunately (for me not you) I have not had to do this yet.

## What you will need

* A soldering iron
* [30AWG wire](https://www.adafruit.com/products/1446)
* Masking tape
* A Marker
* [A JTAG debugger](https://www.adafruit.com/products/1369) (This article will assume you are using a Segger j-link)


August lock main board

{picture}

Solder wires the the pads labeled in the above picture. While the pads are very small the fact that they are through hole will greatly aid in soldering. If your lock is not running factory firmware you can skip soldering to the TX pin. This pin is not used for JTAG and it is a [UART] debug interface. Do yourself a favor and label every wire shortly after soldering it with masking tape and a marker.

{picture}

## Connecting to debugger

With the wires attached connect your j-link debugger in the following way

| Lock | JTAG  Debugger   |
|------|------------------|
| 3.3v | VTref            |
| RST  | nTRST            |
| TDI  | TDI              |
| TDO  | TDO              |
| TMS  | TMS              |
| TCK  | TCK              |
| GND  | RTCK             |
| GND  | GND              |