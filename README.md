# Arduino & Embedded Prototypes

A personal electronics rookie archive of my simulated circuits (Wokwi, Tinkercad, etc. ) and real-world breadboard prototypes, complete with code, wiring diagrams, pinouts, and build photos.

## Project Index

| Project | Description | Key Hardware | Status |
| :--- | :--- | :--- | :--- |
| [**DHT22 OLED Monitor**](./dht22-oled-monitor/) | Reads temperature and humidity and displays live values on an I2C screen. | Arduino UNO, DHT22, 0.96" OLED | Simulated |
| [**LDR Night Lamp**](./LDR-night-lamp/) | Turns on in darkness, turns off only in harsh light (with a twist) | LDR, LED, BC547 NPN Transistor | Tested on breadboard |
| [**Ultrasonic Distance Sesnor**](./ultrasonic-sensor/) | Senses distance of object and flashes LED accordingly | HC-SR04, RGB LED | Simulated |

## Repository Structure
Each project lives in its own self-contained folder:
* `project-name.ino` — Arduino sketch (if required)
* `diagram.json` — Wokwi circuit layout and wiring (if required)
* `circuit-pics/` — Circuit layouts in Falstad, Tinkercad or similar tools
* `libraries.txt` — External libraries (if required)
* `README.md` — Pinout table, Wokwi link (if available), and build notes
* `images/` — Simulation screenshots and breadboard photos
