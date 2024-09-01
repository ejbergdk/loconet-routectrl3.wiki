The Route Controller v3 software has to run on an AVR DA (or possibly DB) processor, as the low level Loconet code uses their inbuilt configurable logic, not available in other AVR's.
There are two ways to make the hardware:

# 1: Full do-it-yourself
If you already have a suitable AVR programmer and prior experience with making circuits involving AVR's, you could make your own hardware. I have a small reference design using an AVR128DA28 [on my homepage](https://www.ejberg.dk/portfolio/loconet-avr-da/#hardware). That page also has an in-depth description of the inner workings of the AVR with regard to how it helps interfacing to Loconet.

# 2: Use a development board
If you are not up to making everything from the ground up, I can recommend the [AVR128DA48 Curiosity Nano evaluation kit](https://www.microchip.com/en-us/development-tool/dm164151). It has an integrated programmer/debugger and a USB serial connection. You'll still have to solder on a few resistors and one transistor, or use it in a solderless breadboard.

[[/images/DSC_2049_web.jpg|schematic]]

You'll need two resistors of 4K7 (4.7 kOhm) and one resistor of 51K (51 kOhm). One general-purpose low-power NPN transistor is also needed. I use a BC547B as they are widely available in Europe. In the US a 2N2222 or 2N3904 is probably easier to get your hands on.
Remember to make a connection between PA1 and PA7.

With the development board solution, you need to have the USB cable connected to power the board. It isn't supplied from Loconet.
