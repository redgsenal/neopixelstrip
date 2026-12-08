# Neopixel Christmas Light: wiring plan and sketch

Files in this folder:
- `neopixelstrip.ino` - Arduino sketch (open in Arduino IDE; needs the Adafruit NeoPixel library from Library Manager)
- `neopixel-wiring-diagram-nano-pinout-speed-pot.jpg` - current wiring diagram (Nano pinout, speed knob, 2 strips, 5V 5A, 3 A fuse)
- `perfboard-layout.jpg` (top view) / `perfboard-layout-bottom.jpg` (bottom view) / `perfboard-layout.md` - perfboard build layout (24 x 30 holes)
- `neopixel-wiring-diagram-nano-pinout.jpg` - earlier diagram without the speed knob
- `neopixel-wiring-diagram.jpg` - first simple block diagram

## Parts
- Arduino Nano V3.0
- 2 x WS2812B strip (5 V), 60 LEDs each = 120 LEDs, chained (strip 1 DO -> strip 2 DIN)
- 5 V 5 A power supply (barrel jack or screw-terminal adapter)
- 1000 uF, 6.3 V+ electrolytic capacitor (watch polarity), placed right next to the 5V power input (across the supply's 5V and GND, after the fuse)
- 330 ohm resistor (data line)
- 3 A fast-blow fuse (blade or glass) in an inline holder on the +5V wire, before the board. Not a PTC: a PTC trips at about twice its hold rating, which is too high for a 5 A supply
- 1 ON/OFF switch (rocker or toggle) rated at least 5 A at 5 V DC (10 A is better), in the +5V wire after the fuse and before the board. Switch the positive side, not ground
- 1 momentary push button (animation select)
- 1 potentiometer, 10 kohm linear (speed knob). Other values also work (see below)
- Common ground everywhere

## Libraries and board setup
- Download the Arduino IDE (version 2 is the current one; Windows, macOS and Linux): https://www.arduino.cc/en/software
- Install guide for the IDE: https://docs.arduino.cc/software/ide-v2/tutorials/getting-started/ide-v2-downloading-and-installing/
- Library needed: **Adafruit NeoPixel** (the only one). In the Arduino IDE open Sketch > Include Library > Manage Libraries, search "Adafruit NeoPixel" and click Install. If it asks to install dependencies, accept.
- Adafruit NeoPixel library source and notes: https://github.com/adafruit/Adafruit_NeoPixel
- Built-in, no install: `Arduino.h` and the standard C/C++ functions the sketch uses (`millis`, `random`, `analogRead`, `memset`, `abs`).
- Board: Arduino Nano, processor ATmega328P. Many Nano V3.0 clones need "ATmega328P (Old Bootloader)". Pick the COM port of the Nano. Clones with a CH340 USB chip need the CH340 driver on Windows.
- Unplug the 5V power supply before uploading over USB.
- How to install and update libraries in the IDE (official guides): https://docs.arduino.cc/software/ide-v2/tutorials/ide-v2-installing-a-library/ and https://support.arduino.cc/hc/en-us/articles/5145457742236-Install-libraries-in-the-Arduino-IDE
  - Open the Library Manager from the left sidebar (the books icon) or Tools > Manage Libraries.
  - To update: open the Library Manager, search "Adafruit NeoPixel". If a newer version exists, the button shows Update instead of Remove; click it. You can also press Ctrl+Shift+P, type "Update" and pick "Check for Arduino Updates" (it also checks libraries).
  - To check the installed version, search "Adafruit NeoPixel" in the Library Manager. If the sketch fails to compile after an update, you can install an earlier version from the version drop-down next to the Install button.
  - IDE 1.8.x users: Sketch > Include Library > Manage Libraries, same steps.

## Troubleshooting: "Unknown USB device" / no COM port
Windows shows "Unknown USB Device" (or "USB device not recognized") and the Nano never appears under Tools > Port. Work through these in order and stop when the Nano shows up in Device Manager under Ports (COM & LPT) as "USB-SERIAL CH340 (COMn)".
1. **Isolate the Nano.** Unplug the 5V power supply and disconnect everything from the Nano (strip data wire, button, pot, perfboard). Plug in the bare Nano by USB. If it is recognized now, something on the perfboard (a solder bridge or short on 5V/GND, or the 5V supply feeding the 5V pin) is the cause: check the board for shorts before reconnecting.
2. **Try another USB cable.** Many mini-USB cables are charge-only and have no data wires. Use a short cable you know carries data (one that came with a phone or camera).
3. **Try another USB port.** Plug directly into the computer (no hub), preferably a USB 2.0 port. Restart the PC if the port was in use.
4. **Install the CH340 driver.** Most Nano V3.0 clones use a CH340 USB chip and Windows has no built-in driver for it. Download the WCH `CH341SER.EXE` driver (or follow SparkFun's guide: https://learn.sparkfun.com/tutorials/how-to-install-ch340-drivers), run it, click Uninstall first and then Install, then unplug and re-plug the Nano.
5. **Update the driver by hand.** Device Manager > Other devices > Unknown device > right-click > Update driver > Browse my computer > "Let me pick" > browse to the extracted driver folder and choose the `CH341SER.INF` file.
6. **Remove stale entries.** In Device Manager use View > Show hidden devices, uninstall any grayed-out CH340, USB Serial or Unknown entries, then unplug and re-plug the Nano.
7. **Windows 11 power setting.** Power Options > Change plan settings > Change advanced settings > USB settings > turn off "USB selective suspend", then re-plug the Nano.
8. **Check the chip.** If Device Manager shows "FT232R USB UART" instead of CH340, the board uses an FTDI chip and needs the FTDI driver, not the CH340 one (the Arduino IDE installs it).
9. **Still unknown?** Try another computer. If it also fails there, the Nano's USB chip or USB connector is probably damaged, so replace the Nano.

Once the COM port appears: Tools > Board > Arduino Nano, Tools > Processor > ATmega328P (Old Bootloader) if the upload fails with "not in sync", and unplug the 5V supply before uploading.

## Wiring
| From | To |
|---|---|
| PSU 5V (+) | 3 A fuse, then the ON/OFF switch, then J1 and the 5V rail: strip 1 5V (J2), strip 2 5V (J3), Nano 5V pin, capacitor (+), pot outer leg 1 |
| PSU GND (-) | J1 and the GND rail: strip 1 GND (J2), strip 2 GND (J3), Nano GND, capacitor (-), pot outer leg 2, button leg B |
| Strip 1 DO (data out) | Strip 2 DIN (data only; power to each strip comes from the rails) |
| J3 (optional) | Strip 2 power terminal. You can skip J3 and put strip 2's 5V and GND wires under J2's screws with strip 1's |
| Nano D6 | 330 ohm resistor, then strip DIN |
| Nano D2 | Button leg A |
| Nano A0 | Pot middle leg (wiper) |

- The button uses INPUT_PULLUP, so no extra resistor is needed.
- Power the Nano from the same 5 V rail. Do not plug USB in while the PSU powers the 5V pin. Unplug the PSU first when uploading code.
- Put the 330 ohm resistor close to the strip's first LED. The capacitor goes next to the 5V power input, across 5V and GND (after the fuse).
- If turning the knob right makes the animation slower, swap the pot's two outer legs.

## Potentiometer notes
- Pot pins (as in the diagram): outer pin 1 = +5V, middle pin = signal/wiper to A0, outer pin 2 = GND.
- The pot is a voltage divider between 5V and GND, so its value does not change the speed range. 10k is ideal for the Nano ADC. Larger pots (for example 400k) also work: the sketch reads twice and smooths, and if the speed still jitters add a 0.1 uF capacitor between A0 and GND.
- To change the speed range, edit `SPEED_FAST_PCT` (25 = 4x faster) and `SPEED_SLOW_PCT` (280 = 2.8x slower).
- A log-taper (A-type) pot makes the speed change feel uneven; a linear (B-type) pot is best.

## Power budget (120 LEDs)
A WS2812B draws up to about 60 mA at full white, so 120 LEDs at full white would need 7.2 A, more than the 5 A supply. Brightness is capped at 80/255, giving about 2.3 A worst case, so a 3 A fuse and the 5 A supply have margin. If you raise BRIGHTNESS, keep it at about 100 or below with the 3 A fuse (a 4 A fuse allows about 120). Both strips are powered from the rails (power injection); only the data wire passes from strip 1 to strip 2. JST-SM connectors are rated about 2 A, so use screw terminals or soldered leads for strip power.

## Animations (button cycles through them; pot sets speed for all)
1. Center pulse waves (first animation after power-up; solid bands 5 LEDs wide leave the middle and travel outward to both ends, one color per wave; set `WAVE_LEN`, `WAVE_GAP`, `WAVE_HUE_STEP`)
2. Color hold (solid colors with no fades: one prominent random color on `PROMINENT_PCT` of the LEDs and `ACCENTS` other random solid colors scattered on the rest, `TWINKLES` LEDs twinkling toward white, and every 30 s the strip snaps to a new look; set `HOLD_MS`, `PROMINENT_PCT`, `ACCENTS`, `TWINKLES`, `TWINKLE_SPEED`)
3. Center wave (rainbow bands spread from the middle outward to both ends; set `CENTER_BANDS` for more bands)
4. Blinking (new random color each blink)
5. Running color (full hue sweep)
6. Random color lights
7. Fade in/out (new random color each cycle)
8. Color wave (full rainbow)
9. Rain (up to 10 drops, each with its own random color and a fading tail; set `RAIN_REVERSE` if drops fall the wrong way)

All animations use the full color range: any hue with random saturation (pastels and vivid colors), gamma corrected. Colors are limited only by the brightness cap.

## Auto-advance
Every `autoMinutes` minutes the sketch switches to a random animation that is neither the current one nor the previous one. `autoMinutes` is a global variable near the top of the sketch: type the number of whole minutes (0 = auto-advance off). It is currently set to 1 (every minute); set it to 3 for a 3-minute cycle. The button still moves to the next animation in order, and it restarts the countdown. Button presses also count for the "previous animation" rule.

## Sketch (needs the Adafruit NeoPixel library)
```cpp
// Neopixel Christmas light - Arduino Nano V3.0 + WS2812B strip
// Button on D2 cycles through 9 animations.
// Potentiometer wiper on A0 controls animation speed (works with any pot value).
// Requires: Adafruit NeoPixel library (Library Manager).

#include <Adafruit_NeoPixel.h>

#define LED_PIN     6
#define BUTTON_PIN  2
#define NUM_LEDS    120    // 2 strips x 60 LEDs, chained (strip 1 DO -> strip 2 DIN)
#define BRIGHTNESS  80     // 0-255. 80 = ~2.3 A worst case for 120 LEDs; keep <= ~100 with a 3 A fuse (5V 5A supply)
#define POT_PIN     A0

// Speed range, as a % of each animation's base interval.
// Knob fully "fast" -> SPEED_FAST_PCT, fully "slow" -> SPEED_SLOW_PCT.
// 25 = 4x faster, 280 = 2.8x slower. Adjust to taste.
#define SPEED_FAST_PCT  25
#define SPEED_SLOW_PCT  280

Adafruit_NeoPixel strip(NUM_LEDS, LED_PIN, NEO_GRB + NEO_KHZ800);

const uint8_t NUM_MODES = 9;
uint8_t mode = 0;
uint8_t prevMode = 255;                 // the animation before this one (255 = none yet)

// Auto-advance: every autoMinutes minutes the sketch jumps to a random animation that is
// neither the current one nor the previous one. Just type the number of minutes (0 = off).
// Can also be changed in code while running.
unsigned long autoMinutes = 1;
unsigned long modeStart = 0;            // when the current animation started
bool lastBtn = HIGH;
unsigned long lastPress = 0, lastStep = 0, step = 0;

// Reads the pot. Reads twice and keeps the second value, because a
// high-resistance pot (like 400k) needs a moment to settle the ADC.
// Light smoothing removes jitter. Works with any pot value (5V to GND).
int readPot() {
  static int smooth = 512;
  analogRead(POT_PIN);
  smooth = (smooth * 7 + analogRead(POT_PIN)) / 8;
  return smooth;
}

// Any color the LED can show: random hue + random saturation (so pastels
// as well as vivid colors), gamma corrected for natural-looking mid-tones.
uint32_t randomColor() {
  return strip.gamma32(strip.ColorHSV(random(65536), random(110, 256), 255));
}

bool due(unsigned long interval) {
  // knob turned right = faster (swap the pot's outer legs if reversed)
  long pct = SPEED_FAST_PCT + (long)(1023 - readPot()) * (SPEED_SLOW_PCT - SPEED_FAST_PCT) / 1023;
  unsigned long scaled = interval * pct / 100;
  if (millis() - lastStep >= scaled) { lastStep = millis(); return true; }
  return false;
}

// Switch to another animation: remember the old one, reset, restart the auto-advance timer.
void changeMode(uint8_t newMode) {
  prevMode = mode;
  mode = newMode;
  step = 0;
  strip.clear();
  strip.show();
  modeStart = millis();
}

void checkButton() {
  bool b = digitalRead(BUTTON_PIN);
  if (lastBtn == HIGH && b == LOW && millis() - lastPress > 200) {
    lastPress = millis();
    changeMode((mode + 1) % NUM_MODES);
  }
  lastBtn = b;
}

void checkAutoAdvance() {
  if (autoMinutes == 0 || millis() - modeStart < autoMinutes * 60000UL) return;
  uint8_t next;
  do { next = random(NUM_MODES); } while (next == mode || next == prevMode);
  changeMode(next);
}

#define CENTER_BANDS 1   // rainbow bands visible on each half of the strip

// 2: center wave - rainbow bands spread from the middle outward to both ends
void centerWave() {
  if (!due(20)) return;
  for (int i = 0; i < NUM_LEDS; i++) {
    int d2 = abs(2 * i - (NUM_LEDS - 1));   // distance from the middle, in half-LEDs
    uint16_t hue = (uint16_t)(step * 256) - (uint32_t)d2 * 65536UL * CENTER_BANDS / NUM_LEDS;
    strip.setPixelColor(i, strip.gamma32(strip.ColorHSV(hue)));
  }
  strip.show(); step++;
}

// 3: blinking, a new random color each blink
void blinkRGB() {
  if (!due(400)) return;
  if (step % 2) strip.clear();
  else strip.fill(randomColor());
  strip.show(); step++;
}

// 4: running color
void running() {
  if (!due(60)) return;
  strip.clear();
  strip.setPixelColor(step % NUM_LEDS, strip.gamma32(strip.ColorHSV((uint16_t)(step * 600))));
  strip.show(); step++;
}

// 5: random colors
void randomLights() {
  if (!due(120)) return;
  strip.setPixelColor(random(NUM_LEDS), randomColor());
  strip.setPixelColor(random(NUM_LEDS), 0);
  strip.show();
}

// 6: fade in/out, a new random color each cycle
uint16_t fadeHue = 0;
uint8_t fadeSat = 255;
void fadeInOut() {
  if (!due(15)) return;
  uint16_t v = step % 510;
  if (v == 0) { fadeHue = random(65536); fadeSat = random(110, 256); }
  uint8_t level = v < 255 ? v : 510 - v;
  strip.fill(strip.gamma32(strip.ColorHSV(fadeHue, fadeSat, level)));
  strip.show(); step++;
}

// 7: color wave
void colorWave() {
  if (!due(20)) return;
  for (int i = 0; i < NUM_LEDS; i++) {
    uint16_t hue = (uint16_t)(step * 256) + (uint32_t)i * 65536UL / NUM_LEDS;
    strip.setPixelColor(i, strip.gamma32(strip.ColorHSV(hue)));
  }
  strip.show(); step++;
}

#define MAX_DROPS    10
#define RAIN_REVERSE false   // true = drops fall from the last LED toward LED 0

struct Drop { int16_t pos; uint8_t speed; uint16_t hue; uint8_t sat; bool on; };
Drop drops[MAX_DROPS];
uint8_t rainBuf[NUM_LEDS][3];

// 8: rain, each drop has its own random color and fading tail
void rain() {
  if (step == 0) {                       // first run after the button press
    memset(rainBuf, 0, sizeof(rainBuf));
    for (uint8_t i = 0; i < MAX_DROPS; i++) drops[i].on = false;
    step = 1;
  }
  if (!due(40)) return;

  // fade every tail a little
  for (int i = 0; i < NUM_LEDS; i++)
    for (uint8_t c = 0; c < 3; c++)
      rainBuf[i][c] = ((uint16_t)rainBuf[i][c] * 190U) >> 8;

  // sometimes start a new drop in a free slot
  if (random(100) < 15) {
    for (uint8_t i = 0; i < MAX_DROPS; i++) {
      if (!drops[i].on) {
        drops[i].pos   = 0;
        drops[i].speed = random(6, 17);          // 6..16 sixteenths of an LED per frame
        drops[i].hue   = random(65536);
        drops[i].sat   = random(110, 256);
        drops[i].on    = true;
        break;
      }
    }
  }

  // move each drop and draw its head
  for (uint8_t i = 0; i < MAX_DROPS; i++) {
    if (!drops[i].on) continue;
    drops[i].pos += drops[i].speed;
    int p = drops[i].pos >> 4;
    if (p >= NUM_LEDS) { drops[i].on = false; continue; }
    uint32_t col = strip.gamma32(strip.ColorHSV(drops[i].hue, drops[i].sat, 255));
    rainBuf[p][0] = col >> 16;
    rainBuf[p][1] = col >> 8;
    rainBuf[p][2] = col;
  }

  for (int i = 0; i < NUM_LEDS; i++) {
    int led = RAIN_REVERSE ? NUM_LEDS - 1 - i : i;
    strip.setPixelColor(led, rainBuf[i][0], rainBuf[i][1], rainBuf[i][2]);
  }
  strip.show();
}

#define HOLD_MS        30000UL   // how long each look stays on
#define PROMINENT_PCT  100        // % of LEDs that get the prominent color
#define ACCENTS        10         // number of other solid colors scattered on the rest
#define TWINKLES       25        // LEDs twinkling at the same time
#define TWINKLE_SPEED  28        // bigger = faster sparkle

// 1: solid colors, no fades. One prominent color covers most LEDs, a few other
//    solid colors are scattered on the rest, and ~25 LEDs twinkle toward white.
//    Every HOLD_MS the whole strip snaps to a new prominent color and a new scatter.
void colorHold() {
  static uint16_t palHue[ACCENTS + 1];   // [0] = prominent color, [1..] = accents
  static uint8_t  palSat[ACCENTS + 1];
  static uint32_t palCol[ACCENTS + 1];
  static uint8_t  which[NUM_LEDS];       // which palette color each LED uses
  static unsigned long holdStart;
  static uint8_t  twLed[TWINKLES];       // which LED each twinkle is on
  static int16_t  twT[TWINKLES];         // sparkle progress; negative = waiting to start

  if (step == 0 || millis() - holdStart >= HOLD_MS) {   // first run, or time for a new look
    for (uint8_t c = 0; c <= ACCENTS; c++) {
      palHue[c] = random(65536); palSat[c] = random(110, 256);
      palCol[c] = strip.gamma32(strip.ColorHSV(palHue[c], palSat[c], 255));
    }
    for (int i = 0; i < NUM_LEDS; i++)
      which[i] = (random(100) < PROMINENT_PCT) ? 0 : random(1, ACCENTS + 1);
    if (step == 0)
      for (uint8_t i = 0; i < TWINKLES; i++) { twLed[i] = random(NUM_LEDS); twT[i] = -random(300); }
    holdStart = millis();
    step = 1;
  }
  if (!due(20)) return;

  for (int i = 0; i < NUM_LEDS; i++) strip.setPixelColor(i, palCol[which[i]]);
  for (uint8_t i = 0; i < TWINKLES; i++) {
    twT[i] += TWINKLE_SPEED;
    if (twT[i] >= 510) { twLed[i] = random(NUM_LEDS); twT[i] = -random(150); }
    if (twT[i] > 0) {
      uint8_t c = which[twLed[i]];
      uint8_t b = twT[i] < 255 ? twT[i] : 510 - twT[i];            // 0..255..0
      uint8_t s = (uint32_t)palSat[c] * (255 - b) / 255;           // fades toward white
      strip.setPixelColor(twLed[i], strip.gamma32(strip.ColorHSV(palHue[c], s, 255)));
    }
  }
  strip.show();
}

#define WAVE_LEN       5         // LEDs in each wave
#define WAVE_GAP       0         // dark LEDs between waves (0 = waves touch)
#define WAVE_HUE_STEP  40503     // hue jump from one wave to the next (out of 65536); ~golden angle = always clearly different

// 0: center pulse waves - solid bands, WAVE_LEN LEDs wide, leave the middle and travel
//    outward to both ends. Each wave has its own color.
void pulseWaves() {
  static uint16_t startHue;
  if (step == 0) { startHue = random(65536); step = 1; }   // first run after the button press
  if (!due(60)) return;
  const int period = WAVE_LEN + WAVE_GAP;
  for (int i = 0; i < NUM_LEDS; i++) {
    int d = (i < NUM_LEDS / 2) ? NUM_LEDS / 2 - 1 - i : i - NUM_LEDS / 2;   // 0 = next to the middle
    long age = (long)step - d;                                               // how long since a wave reached this LED
    uint32_t col = 0;
    if (age >= 0 && age % period < WAVE_LEN) {
      uint16_t hue = startHue + (uint16_t)((uint32_t)(age / period) * WAVE_HUE_STEP);
      col = strip.gamma32(strip.ColorHSV(hue, 255, 255));
    }
    strip.setPixelColor(i, col);
  }
  strip.show(); step++;
}

void setup() {
  randomSeed(analogRead(A1));   // A1 is unconnected, so noise gives a different seed each power-up
  pinMode(BUTTON_PIN, INPUT_PULLUP);
  strip.begin();
  strip.setBrightness(BRIGHTNESS);
  strip.show();
}

void loop() {
  checkButton();
  checkAutoAdvance();
  switch (mode) {
    case 0: pulseWaves();    break;
    case 1: colorHold();     break;
    case 2: centerWave();    break;
    case 3: blinkRGB();      break;
    case 4: running();       break;
    case 5: randomLights();  break;
    case 6: fadeInOut();     break;
    case 7: colorWave();     break;
    case 8: rain();          break;
  }
}
```

## Open items
- The sketch has not been compiled or uploaded by Claude. Verify in Arduino IDE.
- Nano pinout image credit: Last Minute Engineers.
