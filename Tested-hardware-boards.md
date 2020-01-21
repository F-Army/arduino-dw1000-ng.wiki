The list of hardware boards tested by us or the community.

## Decawave DWM1000 pins diagram

![a](https://imgur.com/K92pH04.jpg)

# Arduino Pro Mini 3,3V 8MHz.
| _Arduino_  |   _DW1000_   |
|----------|:-------------:|
| 2 | IRQ (if used)  |
| 10 | CS |
| 11 | MOSI |
| 12 | MISO |
| 13 | CLK |

<img src="https://imgur.com/gOCOIAt.png" width="600">

# NODEMCU 1.0 (ESP8266)

| _NodeMCU 1.0_  |   _DW1000_   |
|----------|:-------------:|
| D5 (GPIO14) | CLK |
| D6 (GPIO12)| MISO |
| D7 (GPIO13) | MOSI |
| D8 (GPIO15) | CS |

![NODEMCU 1.0](https://programarfacil.com/wp-content/uploads/2017/03/nodemcu_pineado.png)

# FemtoBeacon ESP32 LPS (ESP32-PICO-D4 chip, HSPI peripheral)

| _FemtoBeacon_  |   _DW1000_   |
|----------|:-------------:|
| 14 | CLK |
| 12 | MISO |
| 13 | MOSI |
| 18 | CS (DECAWAVE) |

<img src="https://i.imgur.com/G7fYFuc.png" width="400">

# STM32F103 'Blue Pill'
This is the guide to use Blue Pill with Arduino environment --> [BluPill - Arduino](https://alselectro.wordpress.com/2018/11/18/stm32f103-bluepill-getting-started-with-arduino-core/)

| _F103_  |   _DWM1000_   |
|----------|:-------------:|
| PA4 | 17 - CS |
| PA7 | 18 - MOSI |
| PA6 | 19 - MISO |
| AP5 | 20 - CLK |
| PB5 | 22 - IRQ |
| PA0 | 3 - RST |

<img src="https://cdn.instructables.com/F55/91A4/J4IQ2942/F5591A4J4IQ2942.LARGE.jpg?auto=webp&&frame=1&fit=bounds" width="600">

Could be useful to take a look at the [TREK1000 schematic diagram](https://drive.google.com/file/d/1skdC4pniuwIHSjJKBe7PbG8mAMfz7npl/view?usp=sharing)