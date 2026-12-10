# Nixie Clock / Divergence Meter (work in progress)

![Four IN-14 nixie tubes soldered on the display board](images/display-board-side.jpg)

A nixie tube clock and Divergence Meter, inspired by *Steins;Gate*. It's hand-soldered on perfboard with point-to-point wiring and no PCB.

**Status:** the breadboard version works: a microcontroller drives a tube through a shift register and a K155ID1 decoder. The soldered version is a work in progress: 4 of 8 tubes so far.

**Video (build log):** [watch on YouTube](https://youtu.be/82FJ1rPv3Bk)

[![Build log video](https://img.youtube.com/vi/82FJ1rPv3Bk/hqdefault.jpg)](https://youtu.be/82FJ1rPv3Bk)

> **Note:** this README and the build-log video were mainly AI-generated from my own existing material (notes, photos, videos and explanations), then reviewed and edited by me: corrected the technical details, the parts list and the build order, and chose and cropped the photos and clips.

## Features (planned)

- **Clock:** a normal nixie clock on all 8 tubes: `HH,MM,SS`, with tubes 3 and 6 showing only the comma as separators. Time over Wi-Fi (NTP) at first, maybe a real-time clock module later.
- **Divergence Meter: preset worldlines.** Worldlines known from the visual novel, e.g. the Steins;Gate worldline `1.048596` (comma on tube 2). Switched with a tactile button.
- **Divergence Meter: live worldline.** A divergence value from [FrancescoCaracciolo/DivergenceMeter](https://github.com/FrancescoCaracciolo/DivergenceMeter), an API that analyses real-world news and estimates the world's current divergence in Steins;Gate terms.

## How it works

```
                          5 V USB 
                     ┌───────┴────────┐
                     ▼                ▼
            microcontroller      NCH8200HV boost module (5 V → ~170 V)
                     │                │
              serial data             ▼
                     ▼           filter capacitor
           SN74HC595N shift register  │
          (8 outputs = 2 digits)      ▼  through resistor
                     │             tube anode
            4 bits per digit
                     ▼
          K155ID1 BCD decoder ──► sinks one of the digit cathodes 0–9
```

- **Power:** one 5 V USB bus (from a powerbank) feeds both the microcontroller and an NCH8200HV boost module that makes about 170 V.
- **HV capacitor:** a 450 V 100 µF capacitor, desoldered from old CRT TV boards bought at a flea market. It's mostly there for the vibes. It's charged through three 1 kΩ resistors in series, and a 10 MΩ bleeder resistor slowly discharges it after power-off. There's also a push button that discharges it instantly:

  ```
  +170V ──[1kΩ]──[1kΩ]──[1kΩ]──┬──── (+) Cap
                               │
                            [10MΩ]  bleeder
                               │
  GND ─────────────────────────┴──── (−) Cap
  ```
- **Data:** the microcontroller shifts binary into a chain of SN74HC595N shift registers. Each register drives two decoders: bits 0–3 go to one K155ID1, bits 4–7 to the next. So one shift register runs two tubes.
- **Decoding:** the K155ID1 is a Soviet BCD-to-decimal decoder with high-voltage outputs, made for nixie tubes. It turns a 4-bit number into "pull this one cathode low", which lights that digit.
- **The comma:** the IN-14 has 12 cathodes: digits 0–9 plus two decimal points. The K155ID1 only decodes 0–9 and outputs nothing for codes 10–15. The two decimal points look almost the same, so I use only the comma.
  - A diode AND gate watches the two high bits of each 4-bit code. Both high bits set means a code of 12 or more.
  - The gate's output is low-voltage. It goes through two low-voltage transistors (one would be enough, the second makes it more stable), which switch a high-voltage transistor on the comma cathode.

### Parts (full 8-tube build)

| Part | Qty |
|---|---|
| IN-14 (ИН-14) nixie tube | 8 (4 soldered so far) |
| K155ID1 BCD decoder / nixie driver | 8 |
| SN74HC595N shift register | 4 |
| NCH8200HV high-voltage boost module | 1 |
| ESP8266 (NodeMCU, ESP-12E) | 1 (an Arduino Uno on the breadboard) |
| 450 V 100 µF electrolytic capacitor (salvaged from CRT TV boards) | 1 |
| MPSA42 (NPN) / MPSA92 (PNP) high-voltage transistors | as needed |
| 1N4005 diodes | as needed |
| 16-pin IC sockets | 12 |
| 9 × 15 cm prototyping board | 1 |

## Build log

| Stage | |
|---|---|
| **1. First test.** The new IN-14 tubes and the HV converter, powered up for the first time. | ![](images/stage1-first-test.jpg) |
| **2. HV transistor.** Switching the tube with a high-voltage transistor controlled by the Arduino. | ![](images/stage2-hv-transistor.jpg) |
| **3. Multiplexing.** Switching through the HV transistor, multiplexed by the microcontroller. The video has a slow-motion clip where you can see the flicker. | ![](images/stage3-multiplexing.jpg) |
| **4. K155ID1 directly.** The decoder driven straight from the microcontroller pins, without a shift register. | ![](images/stage4-k155id1-direct.jpg) |
| **5. Shift register.** Figuring out how the shift register works, on LEDs. | ![](images/stage5-shift-register.jpg) |
| **6. Full chain on LEDs.** Microcontroller → shift register → K155ID1, with LEDs instead of the tube. | ![](images/stage6-led-chain.jpg) |
| **7. Full chain on a tube.** The same circuit with the tube plugged in: the shift register and the K155ID1 on the breadboard, next to the HV board. | ![](images/stage7-tube-chain.jpg) |
| **8. Soldered version (work in progress).** A control board (ESP8266 + HV converter) and a display board (4 tubes so far). | ![](images/control-board-top.jpg) |

### Soldered boards

**Control / HV board**

| Top | Bottom | Side |
|---|---|---|
| ![](images/control-board-top.jpg) | ![](images/control-board-bottom.jpg) | ![](images/control-board-side.jpg) |

**Display board**

| Top | Bottom | Side |
|---|---|---|
| ![](images/display-board-top.jpg) | ![](images/display-board-bottom.jpg) | ![](images/display-board-side.jpg) |

## What's next

- [ ] Finish the soldered display board
- [ ] Add the remaining 4 tubes
- [ ] Firmware: clock over NTP, then the Divergence Meter modes
- [ ] Real-time clock module (maybe)
- [ ] Case

## Ideas

- A supercapacitor that stores energy and releases it only at boot (through a transistor), to cover the high current draw when the clock is switched on.
