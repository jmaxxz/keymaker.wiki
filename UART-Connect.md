A UART interface is available on the AUG-SL01 smart lock running the factory firmware (788113bb). This interface provides useful debug output (no input). In particular this output provides excellent information about how the lock is interpreting commands it receives over BLE.

### Example output
[<img src="images/August_Connect_UART_Sample.png" height="200" alt="August UART Connect Sample">](images/August_Connect_UART_Sample.png)

## What you will need

* A soldering iron
* [3.3v FTDI usb to serial adapter](https://www.sparkfun.com/products/13746) (a [bus pirate](https://www.sparkfun.com/products/12942) can also be used)
* The correct [Header](http://www.mouser.com/search/ProductDetail.aspx?R=0virtualkey0virtualkeyM50-3600542)

## Solder to test pads
[<img src="images/August_Connect_UART.jpg" height="300" alt="August UART Connect">](images/August_Connect_UART.jpg)

Solder header the the pads as shown in the above picture. These pads are very small, and will require a delicate touch. Before and after soldering on the header test the continuity between all the pads, ensure you did not short any of the pads. **It is strongly recommended that you power the Connect board directly with a bench power. Plugging the device into the wall while not encased is dangerous and should not be done.**

## UART Settings

Baud 115200, 8 bit, no parity, 3.3v, idle high
