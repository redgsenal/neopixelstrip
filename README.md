# Neopixel Christmas Light

A Christmas light built from two chained 60-LED WS2812B strips (120 LEDs) driven by an Arduino Nano V3.0. A button cycles through 9 animations, a knob sets the speed, and the sketch also switches to a random animation every few minutes.

Full details (parts, wiring, troubleshooting, complete sketch): [neopixel-wiring-and-sketch.md](neopixel-wiring-and-sketch.md)

## Files
- `neopixelstrip.ino` - the Arduino sketch
- `neopixel-wiring-and-sketch.md` - full guide: parts, setup, wiring, power budget, animations, troubleshooting, sketch
- `neopixel-wiring-diagram-nano-pinout-speed-pot.jpg` - current wiring diagram
- `perfboard-layout.jpg`, `perfboard-layout-bottom.jpg`, `perfboard-layout.md` - perfboard build layout
- `arduino-nano-pinout.png`, `potentiometer-pinout.png` - pinout references

## Parts
- Arduino Nano V3.0
- 2 x WS2812B 5 V strips, 60 LEDs each, chained (strip 1 DO to strip 2 DIN)
- 5 V 5 A power supply
- 3 A fast-blow inline fuse and an ON/OFF switch on the +5V wire
- 1000 uF capacitor next to the power input, 330 ohm resistor on the data line
- Push button (animation select) and a 10 kohm linear pot (speed)

## Pins
| Nano pin | Connects to |
|---|---|
| D6 | 330 ohm resistor, then strip DIN |
| D2 | Button (other leg to GND) |
| A0 | Pot middle leg (outer legs to 5V and GND) |

Power goes to both strips directly from the 5V and GND rails. Only the data wire passes from strip 1 to strip 2. Grounds are common everywhere.

## Setup
1. Install the Arduino IDE (https://www.arduino.cc/en/software).
2. Install the **Adafruit NeoPixel** library from the Library Manager. It is the only library needed.
3. Select board Arduino Nano, processor ATmega328P (use "Old Bootloader" if the upload fails on a clone) and the Nano's COM port.
4. Unplug the 5V supply, then upload `neopixelstrip.ino` over USB.

If Windows shows "Unknown USB Device", see the troubleshooting section in the full guide (usually a charge-only cable or a missing CH340 driver).

## Animations
Order in the cycle: center pulse waves (first after power-up), color hold, center wave, blinking, running color, random color lights, fade in/out, color wave, rain.

- The button moves to the next animation.
- The pot sets the speed for all of them.
- Every `autoMinutes` minutes (a variable at the top of the sketch, 0 = off) it switches to a random animation that is neither the current nor the previous one.

## Power
Brightness is capped at 80 of 255 (`BRIGHTNESS`), about 2.3 A worst case for 120 LEDs, so the 3 A fuse and the 5 A supply have margin. Keep `BRIGHTNESS` at about 100 or below with the 3 A fuse.
