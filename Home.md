# Laser Lidar Turret
**Team Members: Hyeonjae Park, John Bowzard**

ECE 4180 Fall 2023

# Table of Contents
  * [Description](#description)
  * [Features](#features)
  * [Hardware Used](#hardware-used)
  * [Hardware Pinouts](#hardware-pinouts)
  * [Libraries](#libraries)
  * [Code walkthrough](#code-walkthrough)
  * [Controls](#controls)
  * [Video](#Video)

# Description
The Laser Lidar Turret is designed to act as a Bluetooth controllable motion detection system. By connecting to the Adafruit Bluetooth module mobile app, the end user can manipulate the horizontal and vertical sensor position to the desired field of view. The chassis is equipped with a high definition laser pointer indicating the current direction that the Lidar is pointed and hence where the motion will be detected as well as an RGB LED representing the current state of the robot. When the culprit is caught, an audio exclaiming "FREEZE!" plays and the systems resets.

![](https://i.imgur.com/CDPoVTb.jpg)


# Features
  * Bluetooth X-Y bidirectional control
  * Dual-servo implementation
  * RGB LED state representation (Red = repositioning sensor, Yellow = calibration, Green = Ready)
  * LCD warning message display
  * Lidar motion sensing with laser confirmation
  * Personalized audio message when "intruder" detected

# Hardware Used
  * [Mbed LPC1768 x1](https://os.mbed.com/platforms/mbed-LPC1768/)
  * [uLCD-144-G2 128 by 128 Smart Color LCD x1](https://os.mbed.com/users/4180_1/notebook/ulcd-144-g2-128-by-128-color-lcd/)
  * [RGB LED x1](https://os.mbed.com/users/4180_1/notebook/rgb-leds/)
  * [VL53L0X LIDAR TOF sensor x1](https://www.adafruit.com/product/3317)
  * [Class D audio amplifier x1](https://os.mbed.com/users/4180_1/notebook/tpa2005d1-class-d-audio-amp/)
  * [Sparkfun 8 ohm .1W speaker x1](https://os.mbed.com/users/4180_1/notebook/using-a-speaker-for-audio-output/)
  * [Adafruit Bluetooth LE UART Friend x1](https://os.mbed.com/users/4180_1/notebook/adafruit-bluefruit-le-uart-friend---bluetooth-low-/)
  * [SD card file system x1](https://os.mbed.com/cookbook/SD-Card-File-System)
  * [RC Servo x2](https://www.adafruit.com/product/3317)


# Hardware Pinouts
# Libraries
# Code Walkthrough
# Controls
# Video 

***
