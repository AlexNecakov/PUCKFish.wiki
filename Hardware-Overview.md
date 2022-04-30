# PUCKFish Hardware Documentation

## Overview
This is the hardware documentation for the 2021-22 PUCKFish Senior Design Project for our client, Fathom Fishing. Within this documentation you will find information about how to setup PUCKFish hardware, links to CAD and PCB design projects, our vendor list, bill of materials, sensor spec list (with data sheet links), and images of hardware.

## Setup
To charge the PUCKFish, simply place the device on the wireless charging transmitter (Seen in the image below).
Charging and power on must occur above water to allow the dissolved oxygen probe and prevent damage to charging circuitry.

## CAD Files
[PCB Eagle Project](https://github.com/AlexNecakov/PUCKFish/tree/master/PCB)

[Skeleton CAD Files](https://github.com/AlexNecakov/PUCKFish/tree/master/Structure%20CAD/Skeleton)

[Mold/Meta Mold CAD Files](https://github.com/AlexNecakov/PUCKFish/tree/master/Structure%20CAD/Mold)

## Vendor information and Bill of Materials (BOM)
| Vendor | Item(s) Purchased | Cost |
|---|---|---|
| Adafruit  | [LoRa Feather board](https://www.adafruit.com/product/3178),[Light Sensor](https://www.adafruit.com/product/4681), [Battery](https://www.adafruit.com/product/1578), [SD Card](https://www.adafruit.com/product/4899), [Wireless Charging Transmitter](https://www.adafruit.com/product/2162)  | $273.66  |
| Entropy Resin  | [CCS Resin + Slow Hardener 1.5 Gal kit](https://entropyresins.com/product/ccr-clear-casting-epoxy/)  | $190.00  |
| Atlas Scientific  | [Dissolved Oxygen Kit](https://atlas-scientific.com/kits/gravity-analog-do-kit/)  | $144.99  |
| Arrow | [Pressure](https://www.arrow.com/en/products/ms583730ba01-50/te-connectivity?q=MS583730BA01-50), [Salinity](https://www.arrow.com/en/products/zxct1107sa-7/diodes-incorporated?q=ZXCT1107SA-7) Sensors | $77.58 |
|Radwell | [Salinity](https://www.radwell.com/en-US/Buy/DIODES%20INC/DIODES%20INC/ZXCT1107SA-7), [Pressure](https://www.radwell.com/en-US/Buy/TE%20CONNECTIVITY/TE%20CONNECTIVITY/MS583730BA01-50) |  $55.74|
|Digikey | [Qi Wireless Charging Receiver](https://www.digikey.com/en/products/detail/adafruit-industries-llc/1901/5629432?s=N4IgjCBcoLQBxVAYygMwIYBsDOBTANCAPZQDa4ArAEwIC6AvvYVWeAJwAMEDQA)| $22.01 |
|Defender | [Anti-Torsion Cable](https://www.defender.com/product.jsp?id=6516740) | |
|JLC PCB | [PCB Boards](https://jlcpcb.com/) | $21.80 |

## Sensor/Peripheral Specs
| Sensor | Measurement Collected | Measurement Range | Supply Voltage (V) | Standby Current (uA) | Active Current (mA) | Data Sheet | 
|---|---|---|---|---|---|---|
| MS583730BA01-50 | Pressure, Temperature | 0 - 30 bar | 1.5 - 3.6| 0.6 | 1.25 | [link](https://www.te.com/commerce/DocumentDelivery/DDEController?Action=srchrtrv&DocNm=MS5837-30BA&DocType=DS&DocLang=English) |
| BH1750 | Light | 0 to 65K+ lux | 2.4 - 3.6 | 1 | 0.12 | [link](https://www.mouser.com/datasheet/2/348/bh1750fvi-e-186247.pdf)|
| Atlas Scientific Dissolved Oxygen Probe | Dissolved Oxygen | 0 to 100% saturation | 3.3 - 5 | 1 | 0.3 | [link](https://files.atlas-scientific.com/Gravity-DO-datasheet.pdf) |
| ZXCT1107SA-7 Current Diode | Current/Salinity| 1 uA to 2.064 mA | 2.5 - 3.6 | 3 | 8.5 | [link](https://www.diodes.com/assets/Datasheets/ZXCT1107_10.pdf) |
| MPU-6050 IMU| Acceleration, Orientation, Temperature | 3-axis | 3.3 | 15 | 4.1 | [link](http://www.invensense.com/wp-content/uploads/2015/02/MPU-6000-Datasheet1.pdf) |
| RFM9x LoRa 915 Radio | LoRa | 5 - 20 dbm | 3.3 - 3.7 | 300 |120 | [link](https://www.hoperf.com/data/upload/portal/20190801/RFM96W-V2.0.pdf) |
| Qi Wireless Charging Receiver | n/a | n/a | 5 | 0 | 500 |[link](https://media.digikey.com/pdf/Data%20Sheets/Adafruit%20PDFs/1901_Web.pdf) |

## Images
### PCB Layout
![PCB Layout](https://github.com/AlexNecakov/PUCKFish/blob/master/PCB/Images/LayoutPCB.PNG)
### PCB Render Top
![PCB Render Top](https://github.com/AlexNecakov/PUCKFish/blob/master/PCB/Images/RenderTop.png)
### PCB Render Bottom
![PCB Render Bottom](https://github.com/AlexNecakov/PUCKFish/blob/master/PCB/Images/RenderBot.png)
### Electrical Schematic
![Electrical Schematic](https://github.com/AlexNecakov/PUCKFish/blob/master/PCB/Images/Schematic.PNG)
### Enclosure CAD
![Enclosure CAD](https://user-images.githubusercontent.com/90861387/166058129-50fd2a5b-a1c8-4a9e-8b1b-fb74388b65fa.png)
### Final Hardware
![Final Hardware](https://user-images.githubusercontent.com/90861387/166063708-b37b2db0-357d-4c05-b7fb-dfa9bae4b17e.jpg)