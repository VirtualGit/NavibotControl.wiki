Making the needed electronic circuit is quite easy, especially if you are familiar with do-it-yourself stuffs.
Let's see the schematic :
<p align="center">
<a href="https://raw.githubusercontent.com/wiki/VirtualGit/NavibotArduino/images/navibot-arduino-fritzing_schema.png" target="_blank"><img style="float: right;" src="https://raw.githubusercontent.com/wiki/VirtualGit/NavibotArduino/images/navibot-arduino-fritzing_schema.png" width="250"></a></p>

You will need a standard 5V power supply to power the Teensy and the DS1307 clock. SDA and SCL pins of the clock are connected to the Teensy, and finally, a led is connected to a Teensy output.

Please note that you are not free to choose which pins you will use. You have to use specific pins that depends of the used board. Below is the pins to use for different boards :

Board         |Clock SDA pin|Clock SCL pin|IR LED pin
--------------|-------------|-------------|-----------
Teensy 2.0    | D0 (5)      | D1 (6)      | C7 (10)
Arduino micro | D2 (2)      | D3 (3)      | D13 (13)

The resistor is a standard 1/4 Watt. You may compute its value according to the IR LED you plan to use. You can use this formula : **R = (5 - U) / I**

Where R is the wanted resistor value ih Ohm, U is the LED nominal tension in Volts and I the nominal current in A.

Note that if the board you have choosen is a 3.3V Vcc based, you must replace the value 5 by 3.3 in the formula.

Here is a breadboard view :
<p align="center">
<a href="https://raw.githubusercontent.com/wiki/VirtualGit/NavibotArduino/images/navibot-arduino-fritzing_bb.png" target="_blank"><img style="float: right;" src="https://raw.githubusercontent.com/wiki/VirtualGit/NavibotArduino/images/navibot-arduino-fritzing_bb.png" width="250"></a></p>

And a PCB view :
<p align="center">
<a href="https://raw.githubusercontent.com/wiki/VirtualGit/NavibotArduino/images/navibot-arduino-fritzing_circuit.png" target="_blank"><img style="float: right;" src="https://raw.githubusercontent.com/wiki/VirtualGit/NavibotArduino/images/navibot-arduino-fritzing_circuit.png" width="250"></a></p>