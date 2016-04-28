# Raspberry Pi

![RPI 3](https://www.raspberrypi.org/wp-content/uploads/2016/02/Pi_3_Model_B.png)

I am currently using a 1.2 GHz quad core [RPi 3](https://www.adafruit.com/products/3055) (ARMv8) as the main board running the lite version of Raspbian. It has on-board:

* 802.11n Wifi 
* Bluetooth 4.1 BLE

## Camera Interface (CSI)

* [PiCamera](https://www.adafruit.com/products/3099) is used for video odometry (currently have version 1, 5 Mpixels but moving to 8 Mpixels)

## USB

* A [Logitech c270 camera](http://www.logitech.com/en-us/product/hd-webcam-c270) provides video and microphone capabilities

## I2C

The following is on the I2C bus:

* [MCP23017 16b I/O Expander](https://www.adafruit.com/products/732): 0x20
* Adafruit [BNO055 AHRS](https://www.adafruit.com/products/2472): 0x28
* Adafruit [8x8 LED Matrix](https://www.adafruit.com/products/1052): 0x70 

## Sensors

* [Sharp GP2Y0A21YK0F IR](https://www.adafruit.com/products/164) sensors give 10-80 cm (3.9-31.5 in)
* Pololu [ACS711LC Current sensor](https://www.pololu.com/product/2198) measures up to +/-25 A and up to 30 V

## Motion

* Pololu [TB6612FNG Dual Motor Driver](https://www.pololu.com/product/713) provides 4.5-13.5V at 1A continuous (3A peak) current.
* Motors currently are hacked servos, but moving to 12V 130 rpm gear motors