This is a C++ class to support driving LED dot-matrix displays based on the [Max7221 driver IC](https://github.com/Strooom/Max7221Array/blob/master/Reference%20Materials/MAX7221%20Datasheet.pdf).

The Max7221 supports driving up to 8x8 LEDs and popular uses are driving (up to) 8 seven-segment LED-displays, or an 8x8 dot-matrix LED display.

![8x8 Dot-Matrix-LED - Front](https://github.com/Strooom/Max7221Array/blob/master/Reference%20Materials/8x8-matrix-front.jpg)
![8x8 Dot-Matrix-LED - Back](https://github.com/Strooom/Max7221Array/blob/master/Reference%20Materials/8x8-matrix-back.jpg)

The Max7221 has an [SPI Interface](https://nl.wikipedia.org/wiki/Serial_Peripheral_Interface). This allows to 'daisy-chain' several devices together, constructing larger displays. This is useful to construct larger dot-matrix displays.
