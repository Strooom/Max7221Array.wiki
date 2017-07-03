## Features
* Support a 2D array of up to 256 devices.
* The physical location of the device (it's position in the daisy-chain) can be mapped onto a logical position in the display.
* Each device can be rotated or its axis flipped in order to adjust its physical positioning to 



## Instructions
This is not an Arduino 'library'. In order to use the class, simply **copy** the .cpp and .h files into your project directory. Then you modify a number of class constants according to your hardware configuration : 
* which pin controls the SPI ChipSelect (CS0 line
* how many columns of devices
* how many rows of devices