*This project is still in progress, so the contents of this page may be outdated or incomplete.*

## Overview

While working with Arduino and Adafruit boards is useful for quick results out of the box, there are a number of advantages that come with designing custom electronic boards for a hexapod rover. Among other things, a custom PCB:

- Reduces the need for jumper wires and eases cable management,
- Offers a slimmer profile than three third-party boards,
- Is more robust to movement and catching, and
- Interfaces more elegantly with auxiliary devices, like the XBee.

This new board will use an Atmega 2560, just like the Arduino Mega, and combine the functionality of the Arduino and Adafruit servo driver boards. Additionally, it will interface more directly with the IMU and XBee boards.

## Block Diagram

*Coming soon*

## Bill of Materials

| Part               | Digikey Part Number  | Cost Each (USD) | Quantity | Cost (USD) |
| ------------------ |:-------------------- | --------------: | -------: | ---------: |
| Atmega 2560 QFP | [ATMEGA2560-16AURCT-ND](https://www.digikey.com/product-detail/en/microchip-technology/ATMEGA2560-16AUR/ATMEGA2560-16AURCT-ND/3789436) | 12.35 | 1 | 12.35 |
| Micro USB 2.0 Connector | [609-4616-1-ND](https://www.digikey.com/product-detail/en/amphenol-icc-fci/10118193-0001LF/609-4616-1-ND/2785380) | 0.45 | 1 | 0.45 |
| USB to UART Bridge | [768-1007-1-ND](https://www.digikey.com/product-detail/en/ftdi-future-technology-devices-international-ltd/FT232RL-REEL/768-1007-1-ND/1836402) | 4.50 | 1 | 4.50 |
| Power Multiplexer | [296-46373-1-ND](https://www.digikey.com/product-detail/en/texas-instruments/TPS2113ADRBR/296-46373-1-ND/7033547) | 2.01 | 1 | 2.01 |
| 5V Linear Regulator | [MCP1702T-5002E/CBCT-ND](https://www.digikey.com/product-detail/en/microchip-technology/MCP1702T-5002E-CB/MCP1702T-5002E-CBCT-ND/1979829) | 0.49 | 1 | 0.49 |
| 5.5mm Barrel Jack | [CP-002B-ND](https://www.digikey.com/product-detail/en/cui-inc/PJ-002B/CP-002B-ND/96965) | 0.63 | 1 | 0.63 |
| PWM Driver | [568-8366-5-ND](https://www.digikey.com/product-detail/en/nxp-usa-inc/PCA9685PW112/568-8366-5-ND/2034324) | 2.26 | 2 | 4.52 |
| 5V Buzzer | [433-1028-ND](https://www.digikey.com/product-detail/en/soberton-inc/WT-1205/433-1028-ND/479674) | 0.54 | 1 | 0.54 |
| 3-row, 12-pin RA header | [SAM13035-ND](https://www.digikey.com/product-detail/en/samtec-inc/TSW-104-08-T-T-RA/SAM13035-ND/6691863) | 0.82 | 6 | 4.92 |
| 16MHz Crystal Oscillator | [535-10226-1-ND](https://www.digikey.com/product-detail/en/abracon-llc/ABLS-16.000MHZ-B4-T/535-10226-1-ND/2184261) | 0.27 | 1 | 0.27 |
| | | | | 35.68 |




