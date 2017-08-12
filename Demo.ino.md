*Arduino* sketch to read and display measurements from the MAX31855. 
<img src="https://github.com/SV-Zanshin/MAX31855/blob/master/Images/MAX31855_bb.png" align="center" width="50%"/> 
## Compatibility
No special processor-dependent calls are used and thus this sketch should run on any of the Arduino systems. The serial port speed defaults to 115200 baud. The example program uses hardware serial on Pin 2, but the software SPI version is commented out and can be used as well, the default pin assignments for software SPI mirror those used in hardware SPI, so both modes can be tested without having to switch wires. The example board shown above is for an Arduino Micro and the library has been tested on an Arduino Micro, Arduino ATMega 2560 and an Arduino UNO.

## Function
The MAX31855 is instantiated and initialised in the begin() method and the program loops while making a measurement every 5 seconds and displaying the ambient temperature as well as that of the probe. If the thermocouple is removed or shorted the program will display an appropriate error.
