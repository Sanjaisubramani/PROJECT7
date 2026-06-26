# ⚡ ADAPTIVE-HYBRID-MICROGRID-SYSTEM

> An embedded STM32-based hybrid renewable energy system integrating solar PV and wind generation with automatic source switching, LC power quality conditioning, lithium-ion battery storage with BMS, and real-time parameter monitoring on a 16×2 I2C LCD.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [System Architecture](#system-architecture)
- [Hardware Components](#hardware-components)
- [Software Tools](#software-tools)
- [Circuit & Pin Connections](#circuit--pin-connections)
- [How It Works](#how-it-works)
- [STM32 Control Logic](#stm32-control-logic)
- [Results](#results)
- [Future Scope](#future-scope)

---

## Overview

Standalone renewable energy systems face critical challenges — intermittent generation, voltage instability, and poor power quality — that limit their reliability for real-world use. Traditional inspection and fault detection methods are reactive rather than preventive, and conventional single-source systems cannot adaptively compensate for varying environmental conditions.

This project solves that with an **Adaptive Hybrid Wind–Solar Microgrid** built on embedded control. Solar PV panels and a wind turbine feed into a unified microgrid architecture controlled by an STM32F103 microcontroller (ARM Cortex-M3). The system automatically switches between energy sources based on real-time availability, conditions power through LC filters and transformer coupling, stores energy in a lithium-ion battery pack managed by a 2S BMS, and displays live electrical parameters on a 16×2 I2C LCD — **all without cloud dependency or manual intervention**.

---

## Features

- ✅ Automatic source switching between solar and wind energy via relay module
- ✅ Real-time voltage and current monitoring using ACS712 and voltage divider 
- ✅ LC filter-based power quality conditioning — suppresses harmonics and voltage ripple
- ✅ LM2596 buck converter provides stable regulated DC to all control circuitry
- ✅ Lithium-ion battery storage with 2S BMS — overcharge, over-discharge, and short-circuit protection
- ✅ Constant voltage amplifier for stable battery charging from variable renewable inputs
- ✅ 16×2 I2C LCD displays live voltage, current, power, and system mode
- ✅ STM32 HAL-based firmware — configurable via STM32CubeMX and STM32CubeIDE
- ✅ Predictive fault diagnostics through continuous parameter analysis
- ✅ Modular and scalable design — supports future IoT and grid-connected expansion

---

## System Architecture

The system is divided into three functional layers:

```
┌─────────────────────────────────────────────────────────────────┐
│  GENERATION LAYER    Solar PV Panel + Wind Turbine              │
│                      LC Filter + Capacitor Bank (per source)    │
├─────────────────────────────────────────────────────────────────┤
│  CONTROL LAYER       STM32F103C6T6 (ARM Cortex-M3 @ 72 MHz)     │
│                      Current Sensor(ADC)                        │
│                      5V Relay Module (GPIO) for source switching│
│                      16×2 I2C LCD Display                       │
├─────────────────────────────────────────────────────────────────┤
│  STORAGE LAYER       Constant Voltage Amplifier                 │
│                      2S Battery Management System (BMS)         │
│                      Lithium-Ion Battery Pack (~7.4V nominal)   │
└─────────────────────────────────────────────────────────────────┘
```

### Block Diagram

```
WIND TURBINE ──► Capacitor Bank ──► LC Filter ──► Current Sensor ──┐
                                                  Voltage Divider ──┤
                                                                    ▼
                                                           STM32F103 MCU
                                                                    │
SOLAR PANEL ──────────────► LC Filter ──► Current Sensor ──────────┤
                                          Voltage Divider ──────────┤
                                                                    │
         ┌──────────────────────────────────────────────────────────┘
         │
         ├──► 5V RELAY ──► Multi-Level Inverter ──► AC LOAD (Wind)
         ├──► 5V RELAY ──► Multi-Level Inverter ──► AC LOAD (Solar)
         ├──► 16×2 LCD Display (real-time monitoring)
         └──► Constant Voltage Amplifier ──► 2S BMS ──► Li-Ion Battery
```

---

## Hardware Components

| Component | Model | Interface | Purpose |
|---|---|---|---|
| Microcontroller | STM32F103C6T6 | — | Central control, ADC, GPIO, I2C |
| Current Sensor | ACS712 | ADC (Analog In) | Measure current from each source |
| Relay Module | 5V 2-Channel Relay | GPIO Output | Automatic source switching |
| LC Filter | Inductor + Capacitor | Inline | Harmonic suppression, ripple reduction |
| Buck Converter | LM2596 | — | Regulated 5V supply for control circuits |
| Voltage Amplifier | Constant Voltage Amplifier | — | Stable charging input to BMS |
| Battery Management System | 2S BMS (HX-2S-D20) | B+/B−/P+/P− | Battery protection and cell balancing |
| Battery | Li-Ion 3.7V × 2S | — | Energy storage (~7.4V nominal) |
| Display | 16×2 I2C LCD (HD44780 + PCF8574) | I2C (SDA/SCL) | Real-time parameter display |
| Wind Source | Wind Turbine (PMSG) | — | Kinetic-to-electrical energy conversion |
| Solar Source | Solar PV Panel | — | Photovoltaic energy generation |

---

## Software Tools

| Tool | Purpose |
|---|---|
| **STM32CubeMX** | Graphical peripheral configuration and HAL code generation |
| **STM32CubeIDE** | Firmware development, compilation, and debugging |
| **STM32CubeProgrammer** | Firmware flashing to STM32 flash memory via ST-LINK V2 |

### Arduino Libraries / HAL Functions Used

| Function / Library | Purpose |
|---|---|
| `HAL_ADC_Start()` / `HAL_ADC_GetValue()` | Read analog sensor values |
| `HAL_GPIO_WritePin()` | Control relay switching |
| `HAL_I2C_Master_Transmit()` | Send data to I2C LCD |
| `HAL_Delay()` | Timing delays in control loop |
| `liquidcrystal_i2c.h` | HD44780 LCD driver over I2C |

### STM32 Peripheral Configuration

| Component | Peripheral | Function |
|---|---|---|
| Current Sensor | ADC (PA6) | Measures wind source voltage |
| Current Sensor | ADC (PB0) | Measures solar source voltage |
| 16×2 I2C LCD | I2C1 (SDA/SCL) | Displays system parameters |
| Relay Module | GPIO (PB13) | Controls source switching |
| Battery Monitoring | ADC | Checks battery voltage |

---

## Circuit & Pin Connections

### ACS712 Current Sensor → STM32

| ACS712 Pin | STM32 Pin | Description |
|---|---|---|
| VCC | 5V | Sensor power supply |
| GND | GND | Ground |
| OUT | PA6 / PB0 (ADC) | Analog current output |
| IP+ | Power line in | Current input terminal |
| IP− | Power line out | Current output terminal |

### 5V Relay Module → STM32

| Relay Pin | STM32 Pin | Description |
|---|---|---|
| VCC | 5V | Relay module power |
| GND | GND | Ground |
| IN | PB13 (GPIO Out) | Control signal from STM32 |
| COM | Main power line | Common switching terminal |
| NO | Load circuit | Active when relay is triggered |
| NC | Default load | Active when relay is off |

### 16×2 I2C LCD → STM32

| LCD Pin | STM32 Pin | Description |
|---|---|---|
| VCC | 5V | Display power |
| GND | GND | Ground |
| SDA | PB7 (I2C1 SDA) | I2C data line |
| SCL | PB6 (I2C1 SCL) | I2C clock line |

### 2S BMS → Li-Ion Battery

| BMS Pin | Connection | Description |
|---|---|---|
| B+ | Battery positive | Battery pack positive terminal |
| B− | Battery negative | Battery pack negative terminal |
| B1 / BM | Cell midpoint | Inter-cell voltage monitoring |
| P+ | Load / charger + | Output positive to load |
| P− | Load / charger − | Output negative to load |

### LM2596 Buck Converter

| Pin | Description |
|---|---|
| VIN | Input from renewable source / battery |
| OUTPUT / SW | Switching output to inductor |
| GND | Ground reference |
| FB | Feedback pin for output voltage setting |
| ON/OFF | Enable / disable regulator |

> ⚠️ **Note:** The LM2596 output is set to 5V regulated to power the STM32, sensors, relay, and LCD. Vout = Vref × (1 + R2/R1) where Vref = 1.23V.

---

## How It Works

1. **Boot** — STM32 initializes ADC, I2C, GPIO, UART, and LCD. Displays "HYBRID ENERGY SYSTEM → INITIALIZING" for 3 seconds.
2. **Continuous Sensing** — current sensors on PA6 (wind) and PB0 (solar) are read via ADC every loop cycle.
3. **Source Selection** — If wind voltage (v_pa6) > 5.0V, the system switches to **WIND MODE** (relay LOW). Otherwise, it falls back to **SOLAR MODE** (relay HIGH).
4. **Power Conditioning** — LC filters on each source path suppress switching harmonics and ripple before the signal reaches the relay and inverter stage.
5. **Parameter Calculation** — STM32 computes voltage, current, and power for the active source and formats them for display.
6. **LCD Output** — System status ("WIND CHARGING" / "SOLAR CHARGING") and live V/I/P values are shown on the 16×2 LCD in 5-second intervals.
7. **Battery Charging** — Output from the relay stage passes through the constant voltage amplifier, then into the 2S BMS which safely charges the lithium-ion battery pack.
8. **Fault Monitoring** — Abnormal voltage, current, or temperature readings trigger protective responses via BMS and relay logic.

### Source Switching Logic (simplified)

```c
// Read ADC channels
v_pa6 = (adc_pa6 / 4095.0f) * 3.3f * 4;   // Wind voltage (scaled)
v_pb0 = (adc_pb0 / 4095.0f) * 3.3f * 2.6; // Solar voltage (scaled)

if (v_pa6 > 5.0) {
    HAL_GPIO_WritePin(GPIOB, GPIO_PIN_13, GPIO_PIN_RESET); // WIND MODE
    // Display: "WIND CHARGING", compute V/I/P from wind source
} else {
    HAL_GPIO_WritePin(GPIOB, GPIO_PIN_13, GPIO_PIN_SET);   // SOLAR MODE
    // Display: "SOLAR CHARGING", compute V/I/P from solar source
}
```

### LC Filter Cut-off Frequency

```
fc = 1 / (2π√LC)

Where:
  fc = Cut-off frequency (Hz)
  L  = Inductance (Henry)
  C  = Capacitance (Farad)
```

### Wind Power Equation

```
P = ½ × ρ × A × v³ × Cp

Where:
  P  = Power extracted (Watts)
  ρ  = Air density (kg/m³)
  A  = Swept area of turbine blades (m²)
  v  = Wind velocity (m/s)
  Cp = Power coefficient of turbine
```

### Constant Voltage Amplifier Gain

```
Av = 1 + (Rf / R1)

Where:
  Av = Voltage gain
  Rf = Feedback resistor
  R1 = Input resistor
```

---

## STM32 Control Logic

The STM32F103C6T6 (ARM Cortex-M3, up to 72 MHz) serves as the central intelligence of the system:

- **ADC Module** — Reads analog outputs from current sensors
- **GPIO Output** — Controls relay switching between energy sources
- **I2C Interface** — Drives the 16×2 LCD using only 2 pins (SDA + SCL)
- **UART** — Available for future serial logging or IoT communication
- **HAL Library** — All peripheral interactions use STM32 HAL for portability and readability

Firmware is developed in **STM32CubeIDE**, configured using **STM32CubeMX**, and flashed using **STM32CubeProgrammer** via ST-LINK V2.

---

## Results

The system was successfully built and tested on hardware. Key outcomes:

- The STM32 correctly detected wind vs. solar availability and switched sources in real time with no manual intervention.
- The 16×2 I2C LCD accurately displayed live voltage, current, and power readings for the active energy source.
- The LC filter effectively reduced harmonic distortion and voltage ripple in the output waveform.
- The LM2596 delivered a stable regulated 5V supply to all control components under varying input conditions.
- The 2S BMS successfully protected the lithium-ion battery from overcharge, over-discharge, and short-circuit faults.
- The constant voltage amplifier provided a stable, regulated input to the BMS regardless of fluctuations from the switching stage.
- The system operated continuously across both solar-dominant and wind-dominant test scenarios.

---

## Future Scope

- **IoT Integration** — Add Wi-Fi / LoRa / GSM module for remote monitoring and cloud-based data logging
- **Machine Learning** — Implement predictive energy generation algorithms based on environmental sensor data
- **MPPT** — Integrate Maximum Power Point Tracking for optimized solar panel output under varying irradiance
- **Smart Grid** — Expand to grid-connected mode with grid synchronization and surplus energy export
- **Supercapacitors** — Add supercapacitor bank alongside Li-ion for handling sudden load transients
- **Active Power Filters** — Replace LC passive filters with active power filters for better harmonic compensation
- **Mobile Dashboard** — Develop a mobile app or web dashboard for real-time microgrid visualization and control
- **Modular Expansion** — Add hydro or biomass energy inputs using the existing modular relay architecture

---

> *Built to demonstrate intelligent embedded control of hybrid renewable energy — making sustainable power reliable, one switching cycle at a time.*
