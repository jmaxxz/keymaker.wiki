JTAG is available on the AUG-SL01 smart lock. It is highly recommended prior to altering the locks firmware, or working on this project to backup your device's factory firmware. This will allow you to unbrick your lock's main MCU if something goes awry. I believe it will also let you unbrick the Bluetooth chip as well, but fortunately (for me not you) I have not had to do this yet.

## What you will need

* A soldering iron
* [30AWG wire](https://www.adafruit.com/products/1446)
* Masking tape
* A Marker
* [A JTAG debugger](https://www.adafruit.com/products/1369) (This article will assume you are using a Segger j-link)

## Solder to JTAG Pads
[<img src="images/August_JTAG.jpg" height="300" alt="August JTAG">](images/August_JTAG.jpg)

Solder wires the the pads labeled in the above picture. While the pads are very small the fact that they are through hole will greatly aid in soldering. If your lock is not running factory firmware you can skip soldering to the TX pin. This pin is not used for JTAG and it is a [UART](UART) debug interface. Do yourself a favor and label every wire shortly after soldering it with masking tape and a marker.

I recommend running removing the white plastic insert covering up the LED ring on the front of the lock and placing masking tape over the wires to limit stress on the solder joints.
[<img src="images/August_JTAG_01.jpeg" height="300" alt="August JTAG">](images/August_JTAG_01.jpeg)


## Connecting to debugger

With the wires attached connect your j-link debugger in the following way

| Lock | JTAG  Debugger   |
|------|------------------|
| 3.3v | VTref            |
| RST  | nTRST            |
| TDI  | TDI              |
| TMS  | TMS              |
| TCK  | TCK              |
| GND  | RTCK             |
| TDO  | TDO              |
| GND  | GND              |

### Extracting firmware

1. After connecting your JTAG debugger open _J-Flash_.
2. Select _Create project from template_.
3. Select the _ST\STM32L152CC.jflash_ template.
4. Click Start _J-Flash_.
5. Save project to your home directory.
6. Open _Options>Project Settings_.
7. On the _Target Interface_ tab select _JTAG_.
8. Set speed before and after init to 1000kHz.
9. Select _Target>Connect_.
10. Select _Target>Read back>Entire chip_.
11. Save result as a _.bin_.

At this point we have a complete copy of the MCUs flash memory. In order to have a copy of only the firmware I recommend truncating the file to the first 79968 bytes. If your lock had the factory firmware (version 788113bb) these first 79968 bytes will have a SHA1 hash of `79eee9f9b67d85d49bc1693f70b70efc6d8fbf27`.

### Unbricking lock/Restoring firmware backup

The follow procedure can be used to unbrick the MCU of the lock. It assumes you have made a backup of the locks firmware prior to bricking, and that the lock's JTAG interface is still functioning.

1. After connecting your JTAG debugger open _J-Flash Lite_.
2. Set the _Device_ to _ST STM32L152CC_.
3. Set _Interface_ to _JTAG_.
4. Set _Speed_ to _1000_.
5. Click _OK_.
6. Select previously backed up firmware for the _Data File_.
7. Click _Program Device_.
