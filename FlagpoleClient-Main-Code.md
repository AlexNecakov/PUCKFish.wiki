# FlagpoleClient PlatformIO Project 
### (Main Embedded Software)

## Overview
This is the documentation for the FlagpoleClient PlatformIO project, which contains our main embedded software that runs on the PUCKFish devices. This project can be found in [PUCKFish\FlagpoleClient](https://github.com/AlexNecakov/PUCKFish/tree/master/FlagpoleClient) and was made using the PlatformIO IDE project creation tool. It uses the Arduino framework as a base and PlatformIO to configure build preferences and library dependencies. The majority of the code written is found in [\src\main.cpp](https://github.com/AlexNecakov/PUCKFish/blob/master/FlagpoleClient/src/main.cpp). PlatformIO will install dependencies into \.pio\libdeps\adafruit_feather_m0\. Additional dependencies are tracked in this repository due to various modifications made to work with the PUCKFish platform or have been custom written for this project and are found in [\lib\](https://github.com/AlexNecakov/PUCKFish/tree/master/FlagpoleClient/lib).

## Function List
### `void setup()`
This function is the first of two required by the Arduino Framework to appear in main.cpp, and executes once during startup. This function will initialize the Serial, I2C, and SPI buses, and initialize all the sensors and peripherals by calling their `-init` functions in this order: `rf95Init`, `mpu6050Init`, `ms5Init`, `bh1750Init`, `zxct1107Init`, `gravitydoInit`, `sdInit`. This function will clear all data currently on the PUCKFish to prevent storage from filling during testing/demonstrations, in production, this behavior would be edited in `sdInit`. This function performs a calibration step to find percent saturation for the dissolved oxygen sensor, and must be done while the PUCKFish is not underwater.
### `void loop()`
This function is the second of two required by the Arduino Framework to appear in main.cpp, and executes in a loop after the `setup` function completes. This function polls the pressure sensor to determine whether or not the PUCKFish is surfaced or submerged, then executes code based on the current state. The threshold for surface/submerge uses the value of 1 atm in mbar (1013.25) with an extra 1% tolerance toward detecting surfacing. If the function determines it is surfaced, the PUCKFish will transmit every reading it has collected since last power on in order, one reading per transmission. When it has transmitted every stored reading, the PUCKFish will wait 10 seconds to detect state change and then retransmit if still surfaced. If submerged, the PUCKFish will poll each sensor by calling its corresponding `-loop` function, and constructs an ArduinoJSON packet out of that data to be stored in the onboard SD card unit. The sensors are polled by calling these functions in order: `mpu6050.getEvent`, `bh1750Loop`, `zxct1107Loop`, `gravitydoLoop`, `ms5Loop`. The MPU6050 sensor does not have its own loop function as we are collecting several pieces of data from it and I didn't want to have parameters with references in one function. This is probably not an amazing design choice. While in the submerged state, the PUCKFish will still collect a pressure sensor reading every 10 seconds to determine state, but only do full sensor polling/collection if enough time has passed since the last reading. This can be changed by changing the line `#define POLLING_FREQ` to one of the available enumerations. We have set it to poll every 10 seconds for demonstration purposes.
### `void mpu6050Init()`
This function initializes the mpu6050 acceleration/orientation/temperature sensor driver. It will print out debug information to the Serial Monitor if possible.
### `void bh1750Init()`
This function initializes the bh1750 light sensor driver. It will print out debug information to the Serial Monitor if possible.
### `void zxct1107Init()`
This function initializes the zxct1107 salinity sensor driver. It will print out debug information to the Serial Monitor if possible.
### `void gravitydoInit()`
This function initializes the gravitydo dissolved oxygen sensor driver. It will print out debug information to the Serial Monitor if possible. This function also performs an initial reading from the dissolved oxygen sensor to calibrate percent oxygen saturation. This reading/calibration must be done when the probe is in air, not underwater.
### `void ms5Init()`
This function initializes the ms5837 pressure/temperature sensor driver. It will print out debug information to the Serial Monitor if possible.
### `void rf95Init()`
This function initializes the rf95 LoRa radio driver. It will print out debug information to the Serial Monitor if possible. The radio uses the SPI interface to communicate and requires other SPI devices (our SD card) to be disabled to operate correctly. Disabling occurs during the beginning of this function, no additional functions are needed to restore use to these devices on the SPI interface when needed later.
### `void sdInit()`
This function initializes the sd card driver. It will print out debug information to the Serial Monitor if possible. This function clears out all data currently stored in the SD card. The sd card uses the SPI interface to communicate and requires other SPI devices (our rf95 radio) to be disabled to operate correctly. Disabling occurs during the beginning of this function, no additional functions are needed to restore use to these devices on the SPI interface when needed later.
### `float bh1750Loop()`
This function reads from the bh1750 light sensor. The function returns the sensor light reading. After reading, the light sensor is rearmed to collect another reading.
### `float zxct1107Loop()`
This function reads from the zxct1107 salinity sensor. The function returns the sensor salinity reading.
### `float gravitydoLoop()`
This function reads from the gravitydo dissolved oxygen sensor. The function returns the sensor dissolved oxygen percent saturation reading.
### `float ms5Loop()`
This function reads from the ms5 pressure sensor. The function returns the sensor depth reading.
### `void rf95Loop()`
This function goes through every file currently stores on the SD card and transmits each of them as an individual packet using the rf95 LoRa radio. This function prints out debug information to the Serial Monitor.