# FlagpoleServer PlatformIO Project 
### (Embedded Software for Debugging)

## Overview
This is the documentation for the FlagpoleServer PlatformIO project, which contains embedded software that runs on an Adafruit Feather Board to receive LoRa transmissions from a PUCKFish running the FlagpoleClient project. This project can be found in [PUCKFish\FlagpoleServer](https://github.com/AlexNecakov/PUCKFish/tree/master/FlagpoleServer) and was made using the PlatformIO IDE project creation tool. It uses the Arduino framework as a base and PlatformIO to configure build preferences and library dependencies. The majority of the code written is found in [\src\main.cpp](https://github.com/AlexNecakov/PUCKFish/blob/master/FlagpoleServer/src/main.cpp). PlatformIO will install dependencies into \.pio\libdeps\adafruit_feather_m0\.

## Function List
### `void setup()`
This function is the first of two required by the Arduino Framework to appear in main.cpp, and executes once during startup. This function will initialize the Serial and SPI buses, and initialize the rf95 radio by calling `rf95Init`.
### `void loop()`
This function is the second of two required by the Arduino Framework to appear in main.cpp, and executes in a loop after the `setup` function completes. This function calls `rf95Loop`.
### `void rf95Init()`
This function initializes the rf95 LoRa radio driver. It will print out debug information to the Serial Monitor if possible. 
### `void rf95Loop()`
This function attempts to receive data using the rf95 radio. Any data received is formatted as an ArduinoJSON packet and printed out to the Serial Monitor.