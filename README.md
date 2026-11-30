# -UAV-Payload-Controller

An STM32F411CEU6-based payload controller for UAV applications. It integrates GPS, IMU, LoRa telemetry, a load-cell weight sensor, a flow sensor, microSD logging, USB, and PWM pump control on a single 4-layer PCB designed in KiCad.

![Board Render](docs/images/UAV_payload_3D_view.png)

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [System Architecture](#system-architecture)
- [Hardware](#hardware)
- [Pin Assignment](#pin-assignment)
- [Power Architecture](#power-architecture)
- [PCB Specifications](#pcb-specifications)
- [Schematic Design Notes](#schematic-design-notes)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
- [Firmware Architecture](#firmware-architecture)
- [Project Status](#project-status)
- [Known Issues and Open Items](#known-issues-and-open-items)
- [Tools](#tools)
- [Author](#author)

---

## Overview

The payload controller acts as the onboard data and actuation hub for a UAV. It reads motion and position data, measures payload weight and fluid flow, drives a pump, logs data to microSD, and sends telemetry over a LoRa link. The design uses dedicated buses for each high-rate peripheral to avoid bus contention.

---

## Features

- **STM32F411CEU6** MCU (ARM Cortex-M4, 100 MHz)
- **6-DoF IMU** (ICM-42688-P) on SPI1
- **GPS receiver** (NEO-M8N) on USART1 with 1PPS timing input
- **LoRa telemetry** (RA-02 / SX1278) on SPI2
- **Load-cell weight measurement** (HX711 24-bit ADC)
- **Flow measurement** (FS300A pulse sensor) via timer input capture
- **PWM pump control** with a MOSFET driver and flyback protection
- **Tank level interface** (JSN-SR04T ultrasonic, UART mode) on USART6
- **Flight controller link** on USART2
- **MicroSD data logging** on SPI3
- **USB** full-speed interface
- **Status LED** and SWD debug header
- **12 V input protection** (polyfuse, reverse-polarity Schottky, TVS)

---

## System Architecture

```
                    +------------------------------------+
                    |          STM32F411CEU6             |
                    |                                    |
  ICM-42688-P  <----| SPI1  (PA4-PA7, INT PB0)           |
  NEO-M8N GPS  <----| USART1 (PA9/PA10, PPS PB1)         |
  Flight Ctrl  <----| USART2 (PA2/PA3)                   |
  JSN-SR04T    <----| USART6 (PC6/PC7)                   |
  RA-02 LoRa   <----| SPI2  (PB12-PB15, RST PC13, DIO0 PC14)
  microSD      <----| SPI3  (PC10-PC12, CS PB5, DET PB4) |
  HX711 Load   <----| GPIO  (DOUT PB8, SCK PB9)          |
  FS300A Flow  <----| TIM4_CH2 input capture (PB7)       |
  Pump driver  <----| TIM2_CH3 PWM (PB10)                |
  USB          <----| PA11/PA12                          |
  Status LED   <----| PB2                                |
                    +------------------------------------+
```

---

## Hardware

### Subsystems

| Subsystem | Part | Interface | MCU Pins |
|-----------|------|-----------|----------|
| IMU | ICM-42688-P | SPI1 | PA4, PA5, PA6, PA7, PB0 (INT) |
| GPS | NEO-M8N | USART1 | PA9 (TX), PA10 (RX), PB1 (TIMEPULSE) |
| Flight controller link | UART | USART2 | PA2 (TX), PA3 (RX) |
| LoRa telemetry | RA-02 (SX1278) | SPI2 | PB12, PB13, PB14, PB15, PC13 (RST), PC14 (DIO0) |
| MicroSD logging | microSD socket | SPI3 | PC10, PC11, PC12, PB5 (CS), PB4 (DET) |
| Tank level | JSN-SR04T | USART6 | PC6 (TX), PC7 (RX) |
| Load cell | HX711 | GPIO | PB8 (DOUT), PB9 (SCK) |
| Flow sensor | FS300A | TIM4_CH2 | PB7 |
| Pump control | MOSFET driver | TIM2_CH3 PWM | PB10 |
| USB | USB 2.0 FS | USB OTG | PA11 (DM), PA12 (DP) |
| Debug | SWD | SWD | PA13 (SWDIO), PA14 (SWCLK) |
| Status | LED | GPIO | PB2 |

### Pin Assignment

> The pin map is the reference for firmware. Keep it in sync with the `.ioc` file (STM32CubeMX) and the KiCad schematic.

---

## Power Architecture

```
12 V input (UAV bus)
 ├── F1 polyfuse → D1 Schottky → 12V_PROT
 │     ├── TVS (SMAJ12A)
 │     ├── Pump driver (fused separately)
 │     └── 5 V regulator → +5V_rail
 │           ├── Tank sensor, GPS, USB
 │           └── 3.3 V LDO → +3V3
 │                 ├── MCU, IMU, LoRa, microSD, HX711
 │                 └── Logic pull-ups
```

| Rail | Source | Loads |
|------|--------|-------|
| 12V_PROT | 12 V input, protected | Pump driver |
| +5V_rail | 5 V regulator | JSN-SR04T, GPS, USB |
| +3V3 | 3.3 V LDO | MCU, IMU, LoRa, microSD, HX711, logic |

---

## PCB Specifications

| Parameter | Value |
|-----------|-------|
| Layers | 4 (Signal / GND / Power / Signal) |
| Dimensions | 80 mm × 60 mm |
| Thickness | 1.6 mm |
| Finish | ENIG (recommended) |
| Design tool | KiCad [version] |
| Component count | ~90 |
| RF interface | 50 Ω microstrip to SMA (433 MHz) |

---

## Schematic Design Notes

- **Load cell (HX711):** Excitation negative (LOADCELL_EN) returns to AGND. Unused channel B inputs are tied to AGND. RATE is tied explicitly (GND = 10 SPS).
- **HX711 supply:** Ferrite bead and 10 nF / 100 nF filtering on AVDD, plus 100 nF and 10 µF on DVDD.
- **GPS RF path:** Active-antenna bias network and ESD protection on the RF line, with keep-out zones around the antenna.
- **FS300A input:** Pull-up and RC filter sized for pulse-train input on PB7 (see `docs/design-document.md`).
- **Pump driver:** Gate resistor on MOSFET, flyback diode across the pump, and a separate fuse.
- **Connectors:** Hierarchical labels are used for signals that leave the HX711 sheet to the MCU sheet.

---

## Repository Structure

```
payload-controller/
├── hardware/
│   ├── kicad/              # .kicad_pro, schematic, PCB
│   ├── gerbers/            # Fabrication outputs
│   ├── bom/                # BOM (CSV) with DigiKey part numbers
│   └── datasheets/         # Key component datasheets
├── firmware/
│   ├── Core/               # Application code
│   ├── Drivers/            # STM32 HAL
│   └── payload_controller.ioc
├── docs/
│   ├── design-document.md  # Full technical design document
│   └── images/             # Renders, layout screenshots
└── README.md
```

---

## Getting Started

### Hardware

1. Open `hardware/kicad/` in KiCad [version] or later.
2. Review the schematic sheets and run ERC before making changes.
3. Order the PCB from the files in `hardware/gerbers/` and the BOM in `hardware/bom/`.

### Firmware

1. Install STM32CubeIDE (or STM32CubeMX + your preferred toolchain).
2. Open `firmware/payload_controller.ioc` to review the clock and peripheral configuration.
3. Clock: 8 MHz HSE, PLL to 96 MHz SYSCLK, 48 MHz USB clock.
4. Build the project and flash over SWD (ST-Link) or USB DFU (BOOT0 jumper).

---

## Firmware Architecture

| Priority | Task | Description |
|----------|------|-------------|
| 5 (highest) | IMU acquisition | 100 Hz sampling over SPI1 |
| 4 | GPS parsing | DMA receive on USART1 |
| 3 | LoRa handler | TX/RX over SPI2 |
| 2 | Flow measurement | Input-capture pulse counting |
| 1 | Data logging | microSD writes over SPI3 |
| 0 (idle) | USB CDC, status LED | Low-priority tasks |

Independent watchdog (IWDG): 1 s timeout.

---

## Project Status

- [x] Schematic captured
- [x] PCB layout complete
- [ ] ERC clean (final revision)
- [ ] DRC clean (final revision)
- [ ] Gerbers generated
- [ ] Boards fabricated
- [ ] Boards assembled
- [ ] Power-rail verification
- [ ] Peripheral bring-up (IMU, GPS, LoRa, microSD, HX711, flow sensor)
- [ ] Integrated firmware test

---

## Known Issues and Open Items

| # | Item | Action |
|---|------|--------|
| 1 | PC13/PC14 drive capability | Verify for LoRa RST/DIO0 use |
| 2 | NEO-M8N module voltage variant | Confirm 3.3 V or 5 V VCC |
| 3 | Flight controller logic level | Confirm 3.3 V before connecting |
| 4 | FS300A output type | Measure open-collector vs. push-pull |
| 5 | Pump current | Measure and confirm MOSFET and fuse ratings |
| 6 | Crystal load capacitance | Confirm against crystal datasheet |
| 7 | JSN-SR04T level shifting | Add level shifter on UART lines (5 V device) |

---

## Tools

- KiCad [version]
- STM32CubeMX / STM32CubeIDE
- OrCAD Capture (schematic review)
- DigiKey (BOM validation)

---

## Author

**Shruthi Narayanan**
Electronics and Communication Engineering, VIT Chennai
[LinkedIn](https://linkedin.com/in/shruthi-narayanan-a929012b2) | [GitHub](https://github.com/Shruthi-Narayanan-web)
