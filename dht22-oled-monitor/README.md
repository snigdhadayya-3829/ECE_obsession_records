# Project Name (e.g., DHT22 Temperature & Humidity OLED Monitor)

**Status:** Simulated in Wokwi

**Wokwi Link:** https://wokwi.com/projects/483637724437374977

## Overview
A simple temperature and humidity sensor built on Arduino and simulated on Wokwi. It uses an OLED Display with a DHT22 sensor, and is powered by Arduino Uno R3. 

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
| **DHT22 SDA** | D2 | Digital Pin 2 |
| **OLED VCC** | 3.3V | Power |
| **OLED GND** | GND | Ground |
| **OLED SDA** | A4 | I2C Data |
| **OLED SCL** | A5 | I2C Clock |

##  Pictures
![Wiring Diagram](images/wiring.jpeg)

![Working Model](images/working.jpeg)


## Required Libraries
*(Check `libraries.txt`!)*
* `Adafruit SSD1306`
* `Adafruit GFX Library`
* `DHT sensor library`
