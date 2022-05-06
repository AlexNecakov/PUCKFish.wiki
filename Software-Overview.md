# PUCKFish Software Documentation

## Overview
This is the software documentation for the 2021-22 PUCKFish Senior Design Project for our client, Fathom Fishing. This program runs on an [Adafruit Feather M0 with built-in LoRa RFM95 radio](https://www.adafruit.com/product/3178) connected to our complete PUCKFish electronics board and sensor suite. Within this documentation you will find information about how to install, build, and flash the software onto new boards, dependencies and uses of existing functions, and how to make future changes to the software.

## Dependencies
PUCKFish Software contains the following as software dependencies:
- PlatformIO (either IDE or CLI)
  - [PlatformIO IDE](https://platformio.org/platformio-ide)
  - [PlatformIO CLI](https://platformio.org/install/cli)
- Sensor Drivers
  - [Radiohead RFM95 Driver](https://www.airspayce.com/mikem/arduino/RadioHead/)
  - [BlueRobotics MS5837 Driver](https://github.com/bluerobotics/BlueRobotics_MS5837_Library)
  - [Atlas Scientific Gravity Analog DO Sensor Driver](https://files.atlas-scientific.com/gravity-DO-ardunio-code.pdf)
  - [Adafruit MPU6050 Driver](https://github.com/adafruit/Adafruit_MPU6050)
  - [HP BH1750 Driver](https://github.com/Starmbi/hp_BH1750)
  - Arduino ZXCT1107 Driver (included with install)
  - [Adafruit SD Card Driver](https://github.com/adafruit/SD)
- [ArduinoJSON](https://github.com/bblanchon/ArduinoJson)

## Installation
1. Clone the [PUCKFish GitHub repository](https://github.com/AlexNecakov/PUCKFish)
2. Install PlaformIO IDE or Core as prefered. Follow PlaformIO's [instru](https://docs.platformio.org/en/latest/integration/ide/pioide.html#platformio-for-vscode)[ctions](https://docs.platformio.org/en/latest/core/quickstart.html) for installation. (Remaining instructions here will assume you installed PIO Core and will give needed command line commands to finish setup.)
3. Open the [PUCKFish\FlagpoleClient](https://github.com/AlexNecakov/PUCKFish/tree/master/FlagpoleClient) directory in your terminal of choice
4. Install PlatformIO library dependencies for the project with the command `pio lib install`

## Building
1. Connect the Feather Board to your development computer using the onboard MicroUSB header.
2. Open the [PUCKFish\FlagpoleClient](https://github.com/AlexNecakov/PUCKFish/tree/master/FlagpoleClient) directory in your terminal of choice
3. Build and upload code to the Feather Board with the command `pio run -t upload`

## Debugging
### Viewing Serial Monitor
The PUCKFish will periodically print to Serial Monitor with debug information. Additional information can be printed when additional print statements are added. To view information on serial monitor, connect the Feather Board to your computer, open up the [FlagpoleClient](https://github.com/AlexNecakov/PUCKFish/tree/master/FlagpoleClient) project in PIO Core and run the command `pio device monitor`
### Verifying Transmission of Data over LoRa
If transmissions verification is needed, a second Feather Board with LoRa radio unit can be set up as a receiver to view the data transmitted by the unit under test. To set up the receiver unit, open up the [FlagpoleServer](https://github.com/AlexNecakov/PUCKFish/tree/master/FlagpoleServer) project in PIO Core and build/upload to the receiver with `pio run -t upload`, followed by `pio device monitor`. Data received will be printed out to the Serial Monitor.
### Viewing Data Graphically
To demonstrate data collection/transmission graphically, a Node.js Webserver can also be set up to handle the data received by a Feather Board running the [FlagpoleServer](https://github.com/AlexNecakov/PUCKFish/tree/master/FlagpoleServer) project. If not already installed, install Node.js following [these](https://nodejs.org/en/download/) instructions.  Open up the `FlagpoleWeb` directory in your terminal of choice, and run the `npm install` command for first-time setup. To launch the webserver, change the `serialPath` variable in [app.js](https://github.com/AlexNecakov/PUCKFish/blob/master/FlagpoleWeb/app.js) to your devices COM port, and run the command `node app.js` and navigate to the url [http://localhost:8000/](http://localhost:8000/) in your browser of choice.

## Additional Documentation
For additional information on the main embedded code, including a list of functions, see the [FlagpoleClient](https://github.com/AlexNecakov/PUCKFish/wiki/FlagpoleClient-Main-Code) wiki page. For additional information on the helper project to receive transmitted data, see the [FlagpoleServer](https://github.com/AlexNecakov/PUCKFish/wiki/FlagpoleServer-Receiver-Code) wiki page.