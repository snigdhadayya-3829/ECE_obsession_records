# Project Name (e.g., DHT22 Temperature & Humidity OLED Monitor)

**Status:** Simulated in Wokwi 
**Wokwi Link:** https://wokwi.com/projects/483467675431165953

## Overview
A brief 1–2 sentence description of what this circuit does.

## Components Used
* Arduino UNO R3 (or simulated UNO)
* DHT22 Temperature & Humidity Sensor
* 0.96" I2C OLED Display (SSD1306)
* Jumper wires

## Pinout / Wiring
| Component Pin | Arduino Pin | Notes |
| :--- | :--- | :--- |
| **DHT22 VCC** | 5V | Power |
| **DHT22 GND** | GND | Ground |
| **DHT22 SDA** | D2(2) | Digital Pin 2 |
| **OLED VCC** | 3.3V | Power |
| **OLED GND** | GND | Ground |
| **OLED SDA** | A4 | I2C Data |
| **OLED SCL** | A5 | I2C Clock |

##  Pictures
![Wiring Diagram](images/wiring.JPG)

![Working Model](images/working.JPG)


## Required Libraries
*(Check `libraries.txt` for exact names)*
* `Adafruit SSD1306`
* `Adafruit GFX Library`
* `DHT sensor library`

