## Features
* Support a 2D array of up to 256 devices. (16384 pixels)
* The physical location of the device (it's position in the daisy-chain) can be mapped onto a logical position in the display.
* Each device can be rotated or its axis flipped in order to adjust its physical positioning to 
* An image can be prepared in the MCU displayData RAM, and then the complete displayData RAM contents is transferred to the devices.



## Instructions
This is not an Arduino 'library'. In order to use the class, simply **copy** the .cpp and .h files into your project directory. Then you modify a number of class constants according to your hardware configuration : 
* which pin controls the SPI ChipSelect (CS) line
* how many columns of devices
* how many rows of devices
* in the Constructor definition you specify the mapping of physical position to logical position
* in the Constructor you specify the transformations needed (if any), for each device.