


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
* [reset()](https://github.com/Ynvisible/Ynvisible_Driver_4.2/wiki/ECD.reset())
* [setCounterVoltage(voltage)](https://github.com/Ynvisible/Ynvisible_Driver_4.2/wiki/ECD.setCounterVoltage(voltage))
* [setSwitchingTime(time)](https://github.com/Ynvisible/Ynvisible_Driver_4.2/wiki/ECD.setSwitchingTime(time))
* [setSeqRedVoltage(voltage)](https://github.com/Ynvisible/Ynvisible_Driver_4.2/wiki/ECD.setSeqRedVoltage(voltage))
* [setSeqRedTime(time)](https://github.com/Ynvisible/Ynvisible_Driver_4.2/wiki/ECD.setSeqRedTime(time))
* [setSeqOxiVoltage(voltage)](https://github.com/Ynvisible/Ynvisible_Driver_4.2/wiki/ECD.setSeqOxiVoltage(voltage))
* [setSeqOxiTime(time)](https://github.com/Ynvisible/Ynvisible_Driver_4.2/wiki/ECD.setSeqOxiTime(time))
* [setParVoltage(voltage)](https://github.com/Ynvisible/Ynvisible_Driver_4.2/wiki/ECD.setParVoltage(voltage))
* [setParSwitchTime(time)](https://github.com/Ynvisible/Ynvisible_Driver_4.2/wiki/ECD.setParSwitchTime(time))
* [setSupplyVoltage(voltage)](https://github.com/Ynvisible/Ynvisible_Driver_4.2/wiki/ECD.setSupplyVoltage(voltage))
* [setDrivingMethod(method)](https://github.com/Ynvisible/Ynvisible_Driver_4.2/wiki/ECD.setDrivingMethod(method))
* [setRefreshTime(time)](https://github.com/Ynvisible/Ynvisible_Driver_4.2/wiki/ECD.setRefreshTime(time))
* [setRefreshVoltage(voltage)](https://github.com/Ynvisible/Ynvisible_Driver_4.2/wiki/ECD.setRefreshVoltage(voltage))

## Custom functions for specific designs

* [setNumber1x7(number)](https://github.com/Ynvisible/Ynvisible_Driver_4.2/wiki/ECD.setNumber1x7(number))
* [setNumber2x7(number)](https://github.com/Ynvisible/Ynvisible_Driver_4.2/wiki/ECD.setNumber2x7(number))
* [setBar(number)](https://github.com/Ynvisible/Ynvisible_Driver_4.2/wiki/ECD.setBar(number))