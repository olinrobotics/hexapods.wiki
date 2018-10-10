# SSC-32

## Helpful links

Putting all servos on the Arduino vs. through the SSC-32: http://marc-tetrapod.blogspot.com/2012/10/arduino-ssc-32-servo.html

Buy updated version of our SSC-32: https://www.robotshop.com/en/lynxmotion-ssc-32u-usb-servo-controller.html

It also looks like we bought most of the mechanical components: https://www.robotshop.com/en/lynxmotion.html

User manual for SSC-32 (our current one): http://www.lynxmotion.com/images/html/build136.htm

User manual for SSC-32U: http://www.lynxmotion.com/images/data/lynxmotion_ssc-32u_usb_user_guide.pdf

# Adafruit Servo Shield

Purchase page: https://www.adafruit.com/product/1411  
Adafruit guide: https://learn.adafruit.com/adafruit-16-channel-pwm-slash-servo-shield/overview

## Setup

### soldering
![Board Picture](https://cdn-shop.adafruit.com/970x728/1411-05.jpg "Board Picture")  
We probably want to solder header pins onto the 16 servo connection pins with PWM, V+, and GND pins for each servo.  

We also are going to want to solder a power connector onto the board's V+ and GND pins on the left of the board(see picture).  


### wiring  
In order to use the board with an arduino, you need to connect it to the following pins:  
* 3v and 5v arduino power pins for pwm and i2c chips
* SDL/SDA I2C pins on the arduino
* to control servos, you need seperate power from a power supply to the shield's
  V+ and GND  

We also talked about utilizing both this shield and an IO expansion board. In order
to do this, one possible option is to stack the IO expansion board and the
arduino and then use wires to connect up the servo shield separately in order to
get access to everything.  

## Usage

### Software
Adafruit provides this library for accessing the shield(s) with arduino via I2C:
<https://github.com/adafruit/Adafruit-PWM-Servo-Driver-Library>  

# Arduino Sensor Shield

product page: http://www.yourduino.com/sunshop/index.php?l=product_detail&p=195  
(we may have purchased this somewhere else but this link has some documentation)

# Arduino Mega

Purchase page https://store.arduino.cc/usa/arduino-mega-2560-rev3  

# Other electronics/sensors

## DC-DC Power Module

Purchase page: https://www.dfrobot.com/product-752.html

Wiki: https://www.dfrobot.com/wiki/index.php/Power_Module_(SKU:DFR0205)

A different one that may be useful? https://www.dfrobot.com/product-1552.html

## Relay Module

Purchase page: https://www.dfrobot.com/product-64.html

Wiki: https://www.dfrobot.com/wiki/index.php/Relay_Module_(Arduino_Compatible)_(SKU:_DFR0017)

## Regulator

Purchase page: http://www.castlecreations.com/en/cc-bec-pro-010-0004-01
