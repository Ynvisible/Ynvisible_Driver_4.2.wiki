
# Ynvisible Driver 4 Library Documentation

Documentation of the Ynvisible_Driver_4 library for the Ynvisible Segment Display Driver 4.x

This library allows you to communicate with the Ynvisible Segment Display Driver using the I2C communication protocol.

## Download and including the library

First you need to download the library and install it in the Arduino IDE. Then to include the library in your sketch use:

`#include <Ynvisible_Driver_4.2-1.0.0.h>`

## Create an instance of the ECD object

`YNV_ECD ECD(char address, int number_of_segments);`
* address is the I2C address of the Ynvisible Segment Display driver (generally 43).
* number_of_segments is the number of segments on the display.

## Functions
* [set(next_state)](https://github.com/Ynvisible/Ynvisible_Driver_4.2/wiki/ECD.set(new_state))
* refresh();
* setCounterVoltage(float voltage);
* setSwitchingTime(int time);
* reset();
* setSeqRedVoltage(float v);
* setSeqRedTime(int t);
* setSeqOxiVoltage(float v);
* setSeqOxiTime(int t);
* setParVoltage(float v);
* setParSwitchTime(int t);
* setSupplyVoltage(float v);
* setDrivingMethod(char c);
* setRefreshTime(int t);
* setRefreshVoltage(float v);

## Custom functions for specific designs

* setNumber1x7(int digit);
* setNumber2x7(int digit);
* setBar(int digit);