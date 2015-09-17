**LedMatrix**(uint8_t rows, uint8_t cols)

Constructor for library. Rows and columns refer to the number of 8x8 display rows and columns. The default pins are the Arduino's SPI pins: MOSI, SCK, and SS.

Pins:  
• MOSI (Data) - digital pin 11  
• SCK (Clock) - digital pin 10  
• SS (chip selct/load) - digital pin 13  

**LedMatrix**(uint8_t rows, uint8_t cols, uint8_t mosi, uint8_t clk, uint8_t cs)

Alternate constructor for library that lets you change the default pins used. Currently the library only supports digital pins 8-13 (or those on PORTB).