


Documentation of the Ynvisible Driver 4 library for the Ynvisible Segment Display Driver 4.x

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
* [refresh()](https://github.com/Ynvisible/Ynvisible_Driver_4.2/wiki/ECD.refresh())
* setCounterVoltage(voltage);
* setSwitchingTime(time);
* reset();
* setSeqRedVoltage(voltage);
* setSeqRedTime(time);
* setSeqOxiVoltage(voltage);
* setSeqOxiTime(time);
* setParVoltage(voltage);
* setParSwitchTime(time);
* setSupplyVoltage(voltage);
* setDrivingMethod(method);
* setRefreshTime(time);
* setRefreshVoltage(voltage);

## Custom functions for specific designs

* setNumber1x7(number);
* setNumber2x7(number);
* setBar(number);