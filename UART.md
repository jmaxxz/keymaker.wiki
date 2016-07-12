A UART interface is available on the AUG-SL01 smart lock running the factory firmware (788113bb). This interface provides useful debug output (no input). In particular this output provides excellent information about how the lock is interpreting commands it receives over BLE.

### Example output
[<img src="images/August_UART_Sample.png" height="300" alt="August UART Sample">](images/August_UART_Sample.png)

## What you will need

* A soldering iron
* [30AWG wire](https://www.adafruit.com/products/1446)
* Masking tape
* Marker
* [3.3v FTDI usb to serial adapter](https://www.sparkfun.com/products/13746) (a [bus pirate](https://www.sparkfun.com/products/12942) can also be used)

## Solder to JTAG Header
[<img src="images/August_UART.jpg" height="300" alt="August UART">](images/August_UART.jpg)

Solder wires the the pads labeled in the above picture. While the pads are very small the fact that they are through hole will greatly aid in soldering. Do yourself a favor and label every wire shortly after soldering it with masking tape and a marker. While you are at it, you might want to consider soldering wires onto the [JTAG pads](JTAG).

## UART Settings

Baud 115200, 8 bit, no parity, 3.3v, idle high
