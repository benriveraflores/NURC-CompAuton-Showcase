<div align="center">

# NURC CompAuton — AVC Mechatronics Hardware Showcase

<p>
  <img alt="EDA: KiCad 10" src="https://img.shields.io/badge/EDA-KiCad%2010-blue" />
  <img alt="Controller: RP2040 Pico" src="https://img.shields.io/badge/Controller-RP2040%20Pico-c51a4a" />
  <img alt="Power: 12V LFP" src="https://img.shields.io/badge/Power-12V%20LFP-yellow" />
  <img alt="Status: Rev A Pre-Fab" src="https://img.shields.io/badge/Status-Rev%20A%20Pre--Fab-informational" />
</p>

**Custom KiCad PCB designs and mechatronics architecture for [Northwestern University Robotics Club's (NURC) CompAuton division](https://sites.google.com/u.northwestern.edu/nurc/competitions#h.mz9gmaqq0xr8), building an autonomous two-wheel-drive rover for the 2027 National Robotics Challenge (NRC) Autonomous Vehicle Challenge (AVC).**

</div>

> **About This Repository:** Native KiCad project files, schematics, and fabrication files are stored in the private NURC organization repository for competition compliance. This public showcase documents the hardware architecture, circuit design, and PCB layouts I co-designed as Mechatronics Section Leader and CompAuton Co-Lead. Full design walkthroughs are available upon request.

---

## Table of Contents

- [About](#about)
- [System Overview](#system-overview)
- [Board 1: Main Controller PCB (Work in Progress)](#board-1-main-controller-pcb-work-in-progress)
- [Board 2: MP6619GQ Motor Driver Daughterboard (Rev A)](#board-2-mp6619gq-motor-driver-daughterboard-rev-a)
  - [Specifications](#specifications)
  - [Interfaces and Pinout](#interfaces-and-pinout)
  - [Schematic and Circuit Breakdown](#schematic-and-circuit-breakdown)
  - [PCB Layout](#pcb-layout)
  - [Bring-Up Plan](#bring-up-plan)
- [Credits](#credits)
- [References](#references)

---

## About

Building an autonomous robot requires dividing work cleanly between high-level decision making and low-level electrical control. In our CompAuton rover, a **Raspberry Pi 5** handles computer vision and path planning, while a dedicated mechatronics electronics stack manages battery power, sensor reading, and motor actuation.

Instead of relying on fragile breadboard wiring, our mechatronics subteam designed two custom 2-layer printed circuit boards (PCBs) in KiCad:

1. **Main Controller PCB (Board 1):** Houses the microcontroller, power conversion, sensor connectors, and signal-level translation.
2. **Motor Driver Daughterboard (Board 2):** A compact power board (two per robot, one for each wheel) that safely switches high current from the battery to each drive motor.

To learn more about the club and the CompAuton team, visit the [NURC Competitions page](https://sites.google.com/u.northwestern.edu/nurc/competitions#h.mz9gmaqq0xr8).

---

## System Overview

The table below summarizes how power, sensing, and control signals move across the vehicle:

| Subsystem | Hardware | Role |
| :--- | :--- | :--- |
| **High-Level Compute** | Raspberry Pi 5 | Computer vision and navigation stack communicating with the microcontroller over UART (`UART0`) |
| **Low-Level Controller** | Raspberry Pi Pico (`RP2040`) | Real-time motor PWM control, wheel encoder counting, and sensor polling |
| **Power Distribution** | `12 V, 3 Ah` LFP Battery + `MPM3610` `5 V / 1.2 A` Buck Converter | Supplies `12 V` directly to the motor drivers and converts `12 V` down to `5 V` for the Pico (`VSYS`) and motor encoders |
| **Drivetrain** | 2 × Pololu 100:1 Metal Gearmotor `37Dx57L` (`12 V`) | Independent left and right wheel drive with `5 V` quadrature encoders converted to `3.3 V` logic through an `SN74LVC125A` buffer |
| **Motor Drivers** | 2 × Custom `MP6619GQ` Daughterboards | Dedicated H-bridge motor power stage and current-limit protection for each wheel |
| **Sensors** | 1 × Adafruit `BNO055` 9-DOF IMU + 2 × `VL53L0X` Time-of-Flight Sensors | Orientation sensing (`I2C0`) and left/right obstacle distance measurement (`I2C0` and `I2C1`) |

---

## Board 1: Main Controller PCB (Work in Progress)

> **Status:** Schematic and layout verification in progress. 3D renders, schematic views, and copper layout images will be added to this section once final exports are ready.

The Main Controller PCB is a 2-layer carrier board for the **Raspberry Pi Pico (`RP2040`)**. To simplify debugging and hardware changes after fabrication, the board routes each Pico pin to both an inner mounting header and a parallel outer breakout row, allowing probe access or spare wire connections without modifying traces.

### Key Subsystems and Interfaces

- **Raspberry Pi 5 Serial Link (`UART0`):** Breaks out `GP0` (`TX`), `GP1` (`RX`), and `GND` to exchange velocity commands and telemetry with the Raspberry Pi 5.
- **Dual I2C Sensor Buses:**
  - `I2C0` (`GP4` `SDA0`, `GP5` `SCL0`): Shared by the `BNO055` orientation sensor (with reset on `GP2`) and the left `VL53L0X` distance sensor (with shutdown control `XSHUT` on `GP3`).
  - `I2C1` (`GP26` `SDA1`, `GP27` `SCL1`): Dedicated to the right `VL53L0X` distance sensor (with `XSHUT` on `GP28`).
- **5 V to 3.3 V Encoder Level Shifting (`SN74LVC125A`):** The Pololu motor encoders output `5 V` signals, which exceed the `3.3 V` maximum rating of the Pico's GPIO pins. A quadruple bus buffer powered at `3.3 V` safely translates both motors' quadrature channels (`ENC A` and `ENC B`) into `GP6–GP9`.
- **Dual Motor Driver Headers:** Routes `EN`, `IN1`, `IN2`, `3V3`, and `GND` separately to the left (`GP10–GP12`) and right (`GP19–GP21`) `MP6619GQ` motor driver boards.
- **Onboard 5 V Regulation (`MPM3610`):** Steps the `12 V` LFP battery down to `5 V` (up to `1.2 A`) to power Pico `VSYS` and both motor encoders.

<!--
==========================================================================
MAIN CONTROLLER BOARD MEDIA TEMPLATE
When ready, add your exports to images/ and remove the comment wrappers:
==========================================================================

<p align="center">
  <img src="images/Main_Board_3D_View.png" alt="Main Controller Board 3D Render" width="600" />
</p>

### Specifications

| Parameter | Specification |
| :--- | :--- |
| **Microcontroller** | Raspberry Pi Pico (`RP2040`) |
| **Dimensions** | `XX mm × XX mm` |
| **Stackup** | 2-layer FR-4, `1 oz` copper |
| **Status** | `Rev A` |

### Schematic

<p align="center">
  <img src="images/Main_Board_Schematic.svg" alt="Main Controller Board Schematic" width="760" />
</p>

### PCB Layout

| Top Layer (`F.Cu` + `F.Silkscreen`) | Bottom Layer (`B.Cu` + `B.Silkscreen`) |
| :---: | :---: |
| <img src="images/Main_Board_Layout_Front.png" alt="Main Controller Top Copper and Silkscreen" width="400" /> | <img src="images/Main_Board_Layout_Back.png" alt="Main Controller Bottom Copper and Silkscreen" width="400" /> |
-->

---

## Board 2: MP6619GQ Motor Driver Daughterboard (Rev A)

A microcontroller pin can only source a few milliamps at `3.3 V`, whereas a drive motor can draw several amps at `12 V`. An **H-bridge motor driver** solves this by using internal power transistors to switch battery power across the motor in either direction based on low-power logic signals.

This daughterboard is built around the **Monolithic Power Systems (MPS) `MP6619GQ`** (`5.4–28 V`, up to `5 A` peak, `65 mΩ` per MOSFET). The rover uses two identical boards to drive the left and right wheels independently.

<p align="center">
  <img src="images/MP6619GQ_Board_3D_View.png" alt="MP6619GQ Motor Driver Rev A 3D Render" width="600" />
</p>

### Specifications

| Parameter | Specification |
| :--- | :--- |
| **Driver IC** | MPS `MP6619GQ-Z` (`QFN-19`, `3 × 3 mm`, custom footprint from datasheet Rev. 1.0) |
| **Dimensions** | `54 mm × 40 mm` |
| **Stackup** | 2-layer FR-4, `1 oz` copper |
| **Power Input** | `12 V` nominal from `3 Ah` LFP battery (`XT30PW-M` connector) |
| **Motor Output** | Pololu 100:1 Metal Gearmotor `37Dx57L` (`12 V`, ~3.5 A maximum target per motor) |
| **Logic Interface** | `3.3 V` GPIO from Raspberry Pi Pico (`EN`, `IN1`, `IN2`, `nFAULT`) |
| **Current Limit** | `4.0 A` fixed default (`JP1` open) or `~1.77 A – 3.98 A` adjustable (`JP1` bridged) |
| **Built-in Protection** | Cycle-by-cycle current limiting, over-current (OCP), over-voltage (OVP), under-voltage lockout (UVLO), and thermal shutdown |
| **Status** | `Rev A` schematic and layout verified and signed off; awaiting fabrication and bench bring-up |

### Interfaces and Pinout

| Connector | Type | Pinout | Purpose |
| :--- | :--- | :--- | :--- |
| **J1 (`BATT`)** | `XT30PW-M` | `1: GND`, `2: VIN` | `12 V` battery power input |
| **J2 (`MOTOR`)** | 2-pin screw terminal | `1: OUT2`, `2: OUT1` | H-bridge outputs to motor leads |
| **J3 (`LOGIC`)** | `1×6` pin header | `1: GND`, `2: EN`, `3: IN2`, `4: IN1`, `5: 3V3`, `6: nFAULT` | Control inputs, `3.3 V` pull-up supply, and fault output to the Pico |
| **JP1 (`ISET`)** | 2-pin jumper | `1: ISET`, `2: R3` | Open = fixed `4.0 A` limit; bridged = trimmer-adjustable limit |

#### Control Logic Truth Table

| `EN` | `INx` | `OUTx` | Motor Behavior |
| :---: | :---: | :---: | :--- |
| `0` | Any | High-Z | Driver disabled (shutdown mode, `< 1 µA` draw) |
| `1` | `0` | Low (`GND`) | Half-bridge output driven low |
| `1` | `1` | High (`VIN`) | Half-bridge output driven high |

### Schematic and Circuit Breakdown

Before looking at the full PCB schematic, the reference diagram below from the MP6619 datasheet shows the core structure of the IC: power enters on `VIN`, logic inputs (`EN`, `IN1`, `IN2`) control the internal H-bridge driving `OUT1`/`OUT2`, a sense resistor on `LSS`/`IFB` measures motor current, and an optional resistor on `ISET` adjusts the current limit.

<p align="center">
  <img src="images/MP6619GQ_Board_Tyipical_Application.png" alt="MP6619 Typical Application Circuit from MPS Datasheet" width="520" />
</p>

Our Rev A schematic expands this baseline—adapting the MPS `EV6619-Q-00A` evaluation board by removing the manual DIP switch array, adding `3.3 V`-safe fault signaling for the Pico, and integrating `XT30` and screw-terminal connectors:

<p align="center">
  <img src="images/MP6619GQ_Board_Schematic.svg" alt="MP6619GQ Motor Driver Rev A Schematic" width="760" />
</p>

- **VIN Filter Bank (`C1–C4`, `C8`, `C9`):** Bulk and high-frequency filtering across the `12 V` rail using two `100 µF / 35 V` electrolytic capacitors (`C1`, `C3` — e.g., Panasonic `EEU-FR1V101`), two `4.7 µF` ceramic capacitors (`C2`, `C4`), and two `100 nF` ceramic capacitors (`C8`, `C9`) positioned next to the `VIN` pins to suppress supply ripple and motor switching noise.
- **Internal `VCC` Regulator Bypass (`C6`):** The `MP6619GQ` generates its own internal `5 V` supply on `VCC`, stabilized with a local `1 µF` ceramic capacitor (`C6`). The external `3V3` pin on `J3` is kept isolated from `VCC` and powers only the `nFAULT` pull-up and indicator LED so the Pico remains within `3.3 V` logic limits.
- **Bootstrap Network (`R2`, `C5`, `R5`, `C7`):** `10 Ω` series resistors and `100 nF` capacitors between `BST1/OUT1` and `BST2/OUT2` generate the elevated gate voltage needed to fully turn on the high-side N-channel MOSFETs up to 100% duty cycle.
- **Digital Input Pull-Downs (`R7–R9`):** `4.7 kΩ` pull-down resistors on `IN1`, `IN2`, and `EN` keep the motor outputs disabled whenever the Pico resets or its GPIO pins are unconfigured.
- **Fault Monitoring (`R1`, `D1`, `R13`):** Whenever an over-current event, over-voltage spike, thermal shutdown, or current-limit trip occurs, the open-drain `nFAULT` pin pulls to ground. `R13` (`100 kΩ`) pulls `nFAULT` up to `3.3 V` for digital monitoring by the Pico, while `R1` (`1 kΩ`) and LED `D1` provide visual fault indication on the board.
- **Tunable Current Limiting (`R3`, `RV1`, `R10`, `JP1`):** `LSS` (Low Side Source — the shared source terminal of the internal low-side H-bridge MOSFETs `M2` and `M4`) connects to `IFB` across sense resistor `R10` (`R_ISEN = 50 mΩ`). When the voltage at `IFB` exceeds the trip threshold $V_{\text{ITRIP}}$, current limiting activates and runs a shutdown-and-retry cycle (`1 ms` off-time):

$$V_{\text{ITRIP}} = \frac{0.2 \times 40}{R_{\text{ISET}}\ (\text{k}\Omega)}, \qquad I_{\text{LIM}} = \frac{V_{\text{ITRIP}}}{R_{\text{ISEN}}\ (\Omega)}$$

  - **Fixed Default (`JP1` Open):** Leaving `ISET` floating selects the internal default $V_{\text{ITRIP}} = 200\text{ mV}$, setting $I_{\text{LIM}} = 4.0\text{ A}$. This provides safe margin above our ~3.5 A maximum target per motor.
  - **Adjustable Mode (`JP1` Bridged):** Connects `R3` (`40.2 kΩ`) in series with the `50 kΩ` analog trimmer potentiometer (`RV1`) to ground (`40.2 kΩ` to `90.2 kΩ`), allowing the current limit to be adjusted between **~3.98 A and ~1.77 A** without replacing components.
  - **Sense Resistor Power Rating (`R10`):** Per the datasheet, `R10` requires a power rating of at least $2 \times P_{\text{ISEN}} = 2 \times V_{\text{ITRIP}}^2 / R_{\text{ISEN}}$ with `1%` tolerance (`1.6 W` minimum at `200 mV` across `50 mΩ`). The board uses a `3 W`, `1%`, `2512` shunt resistor (Stackpole `CSM2512FT50L0` or Bourns `CRA2512-FZ-R050ELF`).

### PCB Layout

| Top Layer (`F.Cu` + `F.Silkscreen`) | Bottom Layer (`B.Cu` + `B.Silkscreen`) |
| :---: | :---: |
| <img src="images/MP6619GQ_Board_Layout_Front.png" alt="MP6619GQ Top Copper and Silkscreen" width="400" /> | <img src="images/MP6619GQ_Board_Layout_Back.png" alt="MP6619GQ Bottom Copper and Silkscreen" width="400" /> |

- **Power and Logic Separation:** High-current battery (`J1`) and motor (`J2`) connectors are placed along the bottom edge with wide copper pours carrying `VIN`, `OUT1`, `OUT2`, and `LSS`, while `3.3 V` logic signals (`J3`, pull-downs, and `ISET`) stay grouped along the top edge.
- **Compact Current-Sense Loop:** The `2512` shunt resistor (`R10`) sits immediately adjacent to the `LSS` pins with a 6-via ground return cluster directly on its ground pad to minimize stray inductance and resistance.
- **Thermal Spreading:** A continuous bottom ground plane and stitched via array help conduct heat away from the `3 × 3 mm` `QFN-19` package across the 2-layer, `1 oz` board.

### Bring-Up Plan

- Fabricate and assemble `Rev A` boards.
- Verify idle current draw, internal `5 V` `VCC` regulation, and `EN`/`IN1`/`IN2` output switching on a current-limited `12 V` bench power supply.
- Measure `nFAULT` trip currents with `JP1` open and across the `RV1` range with `JP1` bridged to confirm they match the calculated limits.
- Perform sustained-load thermal testing before integrating two driver boards with the Main Controller PCB.

---

## Credits

Both boards were collaborative efforts within the **NURC CompAuton** mechatronics subteam:

- **Board 1 — Main Controller PCB:** Co-designed with **Max Ventura**. I owned the second half of development, leading schematic and layout cleanup, electrical verification, and preparation for fabrication.
- **Board 2 — MP6619GQ Motor Driver Daughterboard:** Co-designed with **William Ly**. I owned the second half of development, leading schematic and layout cleanup, current-limit and electrical verification, and signoff for fabrication.

---

## References

- [Northwestern University Robotics Club (NURC) — CompAuton](https://sites.google.com/u.northwestern.edu/nurc/competitions#h.mz9gmaqq0xr8)
- Monolithic Power Systems (MPS), *MP6619 — 5.4V to 28V, 5A, H-Bridge Motor Driver Datasheet (Rev. 1.0)*
- Monolithic Power Systems (MPS), *EV6619-Q-00A — H-Bridge Motor Driver Evaluation Board Datasheet (Rev. 1.1)*
- Pololu, *100:1 Metal Gearmotor 37Dx57L mm 12V with 64 CPR Encoder*
- Pololu, *VL53L0X Arduino Library* (`#include <VL53L0X.h>`)
