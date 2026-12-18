# LDR Night Lamp

**Status:** Tested on breadboard

**Tinkercad Link:** https://www.tinkercad.com/things/bqrqDiVJh5U-ldr-night-lamp?sharecode=pAV6s5-Iy50xKFFAtDWSjTcx-6YxOowA5pCswXYU794

## Overview
A humble LDR night lamp built on just a few very basic components, but with a twist. 
Instead of a typical "LED off in bright conditions and LED on in the dark," this project 
uses a specific resistor value to show how the LDR responds to different lighting conditions.

The lower pull-up resistance near the LDR keeps the LED on even in bright room light.
Why is that? The working of the LDR depends on the circuit arrangement. But wait — my circuit is correct!
It should turn off in bright light! NO! The higher the resistance on that top leg, the easier it is to
turn off (or dim out) in milder light. Here it is lower, so it takes way more light to shut it off.
Because of that, it basically waits for sunlight or a harsh phone flash — not because of infrared rays
(CdS LDRs mostly care about visible light), just because those are way brighter than normal room light.
The cadmium sulphide track inside changes resistance with light intensity, and swapping resistors lets
me control the exact brightness where it flips.

I have made a prototype with 10k Ω resistors connected in series to make an actual night lamp as well. 


## Components Used
* Breadboard
* Photo-resistor
* LED
* Solid core hook up wires (or jumper wires)
* BC547 NPN Transistor
* 9V Battery with snap connector
* 10k Ω resistor
* 1k Ω resistor

## Wiring
| Component | Pin | Row Placement | Connection |
| :--- | :--- | :--- | :--- |
| **Transistor(flat side facing you)** | C,B,E | Middle row of one quarter of the breadboard | 3 seperate columns (isolated) |
| **LDR** | Pin 1 | Last row of the quarter | Base column |
| **LDR** | Pin 2 | Last row of the quarter | Emitter column |
| **LED** | Cathode | 1 row above transistor | Collector column |
| **LED** | Anode | 1 row above transistor | 1 hole over from collector column |
| **1k Ω resistor** | Terminal 1 | Row above LED | LED Anode column |
| **1k Ω resistor** | Terminal 2 | Row above LED (few holes ahead) | Shared resistor column |
| **10k Ω resistor** | Terminal 1 | Row between transistor and LDR | Base column |
| **10k Ω resistor** | Terminal 2 | Row between transistor and LDR | Shared resistor column |

##  Pictures

![Circuit](circuit-pics/ldr.jpeg)

![Tinkercad circuit](circuit-pics/tldr.jpeg)

![Light](images/lightt.jpeg)

![Dark](images/dark.jpeg)

![Series](images/proto.jpeg)
