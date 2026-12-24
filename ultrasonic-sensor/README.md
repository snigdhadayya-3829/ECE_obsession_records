# Ultrasonic Distance Sensor

**Status:**
* Simulated in Wokwi
* Simulated in Tinkercad

**Wokwi Link:** https://wokwi.com/projects/484274571000333313

**Tinkercad Link:** https://www.tinkercad.com/things/c3AAEMaGkso-ultrasonic-distance-sensor-with-rgb-led?sharecode=OWCFjg6Hu_KI0m5XqjsmVBcMEwcESwgj-I8WMexBjgA

## Overview
Ultrasonic distance sensor, using HC-SR04 device, which flashes the RGB LED according to the distance of the object. It is powered by Arduino R3. 

## Components Used
* Arduino UNO R3 (or simulated UNO)
* HC-SR04 Ultrasonic Sensor
* RGB LED
* Jumper wires
* 330 Ω resistors

## Pinout / Wiring
| Component Pin | Arduino Pin | Notes |
| :--- | :--- | :--- |
| **HC-SR04 VCC** | 5V | Power |
| **HC-SR04 GND** | GND | Ground |
| **HC-SR04 TRIG** | D11 | Digital Pin 11 |
| **HC-SR04 ECHO** | D12 | Digital Pin 12 |
| **RBG: R** | D3 | Digital Pin 3 (with 330 Ω resistor) |
| **RBG: B** | D6 | Digital Pin 6 (with 330 Ω resistor) |
| **RBG: G** | D5 | Digital Pin 5 (with 330 Ω resistor) |
| **RBG: CATHODE** | GND | Ground |

##  Pictures
![Wiring Diagram](images/tinkerwiring.JPG)

![Working RED](images/tinkerred.JPG)

![Working YELLOW](images/tinkeryellow.JPG)

![Working GREEN](images/tinkergreen.JPG)

![Wiring Diagram](images/wokwiwiring.JPG)

![Working RED](images/wokwired.JPG)

![Working YELLOW](images/wokwiyellow.JPG)

![Working GREEN](images/wokwigreen.JPG)
