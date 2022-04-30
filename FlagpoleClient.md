# FlagpoleClient PlatformIO Project 
### (Main Embedded Software)

## Overview
This is the documentation for the FlagpoleClient PlatformIO project, which contains our main embedded software that runs on the PUCKFish devices. This project can be found in `PUCKFish\FlagpoleClient` and was made using the PlatformIO IDE project creation tool. It uses the Arduino framework as a base and PlatformIO to configure build preferences and library dependencies. The majority of the code written is found in `\src\main.cpp`. PlatformIO will install dependencies into `\.pio\libdeps\adafruit_feather_m0\`. Additional dependencies are tracked in this repository due to various modifications made to work with the PUCKFish platform or have been custom written for this project and are found in `\lib\`.

## Function List
### setup()
This function is the first of two required by the Arduino Framework to appear in main.cpp, and executes once during startup. This function will initialize the Serial, I2C, and SPI buses, and initialize all the sensors and peripherals by calling their `-init` functions in this order: `rf95Init`, `mpu6050Init`, `ms5Init`, `bh1750Init`, `zxct1107Init`, `gravitydoInit`, `sdInit`. This function will clear all data currently on the PUCKFish to prevent storage from filling during testing/demonstrations, in production, this behavior would be edited in `sdInit`.
### loop()
This function is the second of two required by the Arduino Framework to appear in main.cpp, and executes in a loop after the `setup` function completes. This function polls the pressure sensor to determine whether or not the PUCKFish is surfaced or submerged, then executes code based on the current state. The threshold for surface/submerge uses the value of 1 atm in mbar (1013.25) with an extra 1% tolerance toward detecting surfacing. If the function determines it is surfaced, the PUCKFish will transmit every reading it has collected since last power on in order, one reading per transmission. When it has transmitted every stored reading, the PUCKFish will wait 10 seconds to detect state change and then retransmit if still surfaced. If submerged, the PUCKFish will poll each sensor by calling its corresponding `-loop` function, and constructs an ArduinoJSON packet out of that data to be stored in the onboard SD card unit. The sensors are polled by calling these functions in order: `mpu6050.getEvent`, `bh1750Loop`, `zxct1107Loop`, `gravitydoLoop`, `ms5Loop`. While in the submerged state, the PUCKFish will still collect a pressure sensor reading every 10 seconds to determine state, but only do full sensor polling/collection if enough time has passed since the last reading. This can be changed by changing the line `#define POLLING_FREQ` to one of the available enumerations. We have set it to poll every 10 seconds for demonstration purposes.
### mpu6050Init()
This function initializes the mpu6050 acceleration/orientation/temperature sensor driver. It will print out debug information to the Serial Monitor if possible.
### bh1750Init()
This function initializes the bh1750 light sensor driver. It will print out debug information to the Serial Monitor if possible.
### zxct1107Init()
This function initializes the zxct1107 salinity sensor driver. It will print out debug information to the Serial Monitor if possible.
### gravitydoInit()
This function initializes the gravitydo dissolved oxygen sensor driver. It will print out debug information to the Serial Monitor if possible.
### ms5Init()
This function initializes the ms5837 pressure/temperature sensor driver. It will print out debug information to the Serial Monitor if possible.
### rf95Init()
This function initializes the rf95 LoRa radio driver. It will print out debug information to the Serial Monitor if possible. The radio uses the SPI interface to communicate and requires other SPI devices (our SD card) to be disabled to operate correctly. Disabling occurs during the beginning of this function, no additional functions are needed to restore use to these devices on the SPI interface when needed later.
### sdInit()
This function initializes the sd card driver. It will print out debug information to the Serial Monitor if possible. The sd card uses the SPI interface to communicate and requires other SPI devices (our rf95 radio) to be disabled to operate correctly. Disabling occurs during the beginning of this function, no additional functions are needed to restore use to these devices on the SPI interface when needed later.