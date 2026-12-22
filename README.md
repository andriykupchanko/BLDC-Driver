# BLDC Driver for Slot Car

A 3-phase brushless DC (BLDC) motor driver designed in **KiCad** for a **slot car** project.

The schematic is built around an **STM32G431KBU6** microcontroller, three **IR2101STRPBF** half-bridge gate drivers, and six **CSD18543Q3AT** N-channel MOSFETs (three half-bridges driving Phases A, B, and C).

---

## Key Specifications

- **Power Supply:** `+15V` input (with `SVT12100VB` Schottky diode protection)
- **Logic Rail:** `+3.3V` via `MIC5205-3.3YM5` linear voltage regulator
- **Drive Topology:** 3 independent half-bridge channels (`HIN` / `LIN` for Phases A, B, and C)
- **Programming & Debugging:** **SWD** interface (`SWDIO`, `SWCKL`, `NRST`, `+3.3V`, `GND`)
- **Motor Outputs:** `Phase A` (`PhA1`), `Phase B` (`PhB1`), `Phase C` (`PhC1`)
- **EDA Tool:** KiCad E.D.A. `10.0.5` (`new_BLDC_Driver.kicad_sch`)

---

## Bill of Materials (Main Components)

| Designator | Part Number / Value | Description |
| :--- | :--- | :--- |
| `U12` | `STM32G431KBU6` | Microcontroller (PWM generation and phase control) |
| `U2` | `MIC5205-3.3YM5` | `+3.3V` linear voltage regulator (LDO) |
| `U3`, `U7`, `U10` | `IR2101STRPBF` | High- and low-side gate drivers (3x) |
| `U4`–`U6`, `U8`–`U9`, `U11` | `CSD18543Q3AT` | Power N-channel MOSFETs (6x) |
| `D1` | `SVT12100VB` | Input Schottky diode |
| `D2`–`D4` | `1N4148W` | Bootstrap diodes for gate drivers (3x) |
| `L2` | `742792664` | Analog power filter element for `VDDA` |
| `R1`–`R6` | `10 Om` | MOSFET gate resistors (6x) |
| `C1` | `2.2 uF` | `+3.3V` regulator output capacitor |
| `C2` | `470 pF` | Bypass capacitor (`BP` pin on `U2`) |
| `C3` / `C4` | `1 uF` / `10 nF` | MCU `+3.3V` decoupling capacitors |
| `C6`, `C8`, `C10` | `0.1 uF` | Gate driver `VCC` local decoupling capacitors |
| `C7`, `C9`, `C11` | `0.1 uF` | Bootstrap capacitors (`VB`–`VS`) |
| `C5` | — | `+15V` input capacitor (value TBD) |

---

## Microcontroller Pinout (`STM32G431KBU6`)

| MCU Port | Pin | Net Label | Function |
| :--- | :--- | :--- | :--- |
| `PA8` | 18 | `HIN A` | Phase A high-side gate driver input |
| `PA9` | 19 | `LIN A` | Phase A low-side gate driver input |
| `PA10` | 20 | `HIN B` | Phase B high-side gate driver input |
| `PA11` | 21 | `LIN B` | Phase B low-side gate driver input |
| `PA12` | 22 | `HIN C` | Phase C high-side gate driver input |
| `PA15` | 25 | `LIN C` | Phase C low-side gate driver input |
| `PA13` | 23 | `SWDIO` | SWD data line |
| `PA14` | 24 | `SWCKL` | SWD clock line (SWCLK) |
| `PG10-NRST` | 4 | `NRST` | Microcontroller reset |

---

## Repository Contents

- `new_BLDC_Driver.pdf` — Exported KiCad schematic.

## Roadmap

- [ ] Specify the value of input capacitor `C5`
- [ ] Design the PCB layout to fit slot car chassis dimensions
- [ ] Add throttle input / telemetry interface (if needed)
- [ ] Develop BLDC motor control firmware for STM32G431
- [ ] Test under load on the track[new_BLDC_Driver.pdf](https://github.com/user-attachments/files/36726010/new_BLDC_Driver.pdf)
