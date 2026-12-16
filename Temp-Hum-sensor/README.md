# Project Name (e.g., DHT11 Temperature & Humidity OLED Monitor)

**Status:** Simulated in Wokwi (Ready for breadboard build)  
**Wokwi Link:** [Paste your Wokwi project share URL here]

## Overview
A brief 1–2 sentence description of what this circuit does.

## Components Used
* Arduino UNO R4 WiFi (or simulated UNO)
* DHT11 Temperature & Humidity Sensor
* 0.96" I2C OLED Display (SSD1306)
* Jumper wires & breadboard

## Pinout / Wiring

| Component Pin | Arduino Pin | Notes |
| :--- | :--- | :--- |
| **DHT11 VCC** | 5V | Power |
| **DHT11 GND** | GND | Ground |
| **DHT11 DATA** | D2 | Digital Pin 2 |
| **OLED VCC** | 5V | Power (or 3.3V depending on module) |
| **OLED GND** | GND | Ground |
| **OLED SDA** | A4 (or SDA) | I2C Data |
| **OLED SCL** | A5 (or SCL) | I2C Clock |

##  Pictures

![Wiring Diagram](images/wiring.jpg)

![Working Model](images/working.jpg)


## Required Libraries
*(Check `libraries.txt` for exact names)*
* `Adafruit SSD1306`
* `Adafruit GFX Library`
* `DHT sensor library`

## Notes for Real-World Build / Future Port
* Add any quirks, resistor values (e.g., 10kΩ pull-up if using a bare DHT11), or notes for porting to ESP32 later.
