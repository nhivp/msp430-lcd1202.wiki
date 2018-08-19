> STE2007 - 96 x 68 Single Chip LCD Controller/Driver

## Features

* The STE2007 is a low power LCD driver, capable to drive 96 columns and up to 68 lines, designed for monochrome displays.
* The STE2007 features the three standard serial interfaces (3 and 4 lines serial, I2C interface).

## 3-lines 9 bit Serial Interface

It consists of three lines:
* SDAIN/SDAOUT Serial Data
* SCLK Serial Clock
* !CS Peripheral enable: - Active Low- Enables and Disables the serial interface

## 4-Line SPI

It consists of four lines:
  * SDA Serial Data
  * SCL Serial Clock
  * !CS Peripheral enable: - Active Low- Enables and Disables the serial interface
  * Mode selection (D/!C).

The serial interface is active only if the !CS line is low. If !CS is low after the positive edge of
!RES, the serial interface is ready to receive data after the internal reset time.



