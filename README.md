<div align="center">

# NURC CompAuton — AVC Mechatronics Hardware Showcase

**Custom PCB designs and mechatronics architecture for Northwestern University Robotics Club's (NURC) autonomous 2WD vehicle competing in the 2027 National Robotics Challenge (NRC) Autonomous Vehicle Challenge (AVC).**

![EDA](https://img.shields.io/badge/EDA-KiCad_10-blue)
![MCU](https://img.shields.io/badge/Controller-Raspberry_Pi_Pico_(RP2040)-c51a4a)
![Power](https://img.shields.io/badge/Power-12V_LFP_%7C_5V_%7C_3.3V-yellow)
![Status](https://img.shields.io/badge/Status-Rev_A_Pre--Fab-informational)

</div>

> **Repository Note:** Native KiCad project files, schematics, and Gerbers live in the private NURC organization repository for competition compliance. This public showcase documents the hardware architecture, circuit design, and PCB layouts I co-designed as Mechatronics Section Leader and CompAuton Co-Lead. Full design walkthroughs are available upon request.

---

## Table of Contents

- [System Overview](#system-overview)
- [Board 1: MP6619GQ Motor Driver Daughterboard (Rev A)](#board-1-mp6619gq-motor-driver-daughterboard-rev-a)
  - [Specifications](#specifications)
  - [Interfaces & Pinout](#interfaces--pinout)
  - [Schematic & Circuit Breakdown](#schematic--circuit-breakdown)
  - [PCB Layout](#pcb-layout)
  - [Bring-Up Plan](#bring-up-plan)
- [Board 2: Main Controller PCB — RP2040 Carrier Board (In Progress)](#board-2-main-controller-pcb--rp2040-carrier-board-in-progress)
- [Repository Structure](#repository-structure)
- [References](#references)

---

## System Overview

The CompAuton vehicle is a two-wheel-drive autonomous rover split into a high-level compute layer and a low-level mechatronics layer. A **Raspberry Pi 5** handles computer vision and high-level control over UART, while a **Raspberry Pi Pico (RP2040)** manages real-time motor control, encoder feedback, and onboard sensing across two custom 2-layer PCBs:

| Subsystem | Hardware | Role |
| :--- | :--- | :--- |
| **High-Level Compute** | Raspberry Pi 5 | Computer vision and autonomy stack (UART0 link to Pico) |
| **Low-Level Controller** | Raspberry Pi Pico (`RP2040`) | Motor PWM/direction, quadrature encoders, and sensor polling |
| **Power System** | `12 V, 3 Ah` LFP Battery + `MPM3610` `5 V / 1.2 A` Buck | `12 V` direct to motor drivers; `5 V` to Pico `VSYS` and motor encoders |
| **Drivetrain** | 2 × Pololu 100:1 Metal Gearmotor `37Dx57L` (`12 V`) | Independent left/right wheel drive with 5 V encoders stepped down to 3.3 V via `SN74LVC125A` |
| **Motor Drivers** | 2 × Custom `MP6619GQ` Daughterboards | Dedicated H-bridge power stage and current-limit protection per wheel |
| **Sensors** | 1 × Adafruit `BNO055` 9-DOF IMU + 2 × `VL53L0X` ToF | Orientation (`I2C0`) and left/right distance sensing (`I2C0` & `I2C1`) |

---

## Board 1: MP6619GQ Motor Driver Daughterboard (Rev A)

A compact 2-layer H-bridge driver board built around the **MPS MP6619GQ** (`5.4–28 V`, `5 A` peak, `65 mΩ` per MOSFET). The robot uses two identical boards to drive the left and right wheels separately from the 12 V LFP battery under 3.3 V control from the Raspberry Pi Pico.

<p align="center">
  <img src="images/MP6619GQ_Board_3D_View.png" alt="MP6619GQ Motor Driver Rev A 3D Render" width="600" />
</p>

### Specifications

| Parameter | Specification |
| :--- | :--- |
| **Driver IC** | MPS `MP6619GQ-Z` (`QFN-19`, `3 × 3 mm`, custom footprint from datasheet) |
| **Dimensions** | `54 mm × 40 mm` |
| **Stackup** | 2-layer FR-4, `1 oz` copper |
| **Power Input** | `12 V` nominal from `3 Ah` LFP battery (`XT30PW-M`) |
| **Motor Output** | Pololu 100:1 Metal Gearmotor `37Dx57L` (`12 V`, ~3.5 A max target per motor) |
| **Logic Interface** | `3.3 V` GPIO from Raspberry Pi Pico (`EN`, `IN1`, `IN2`, `nFAULT`) |
| **Current Limit** | `4.0 A` fixed default (`JP1` open) or `~1.77 A – 3.98 A` adjustable (`JP1` bridged) |
| **Protection** | Cycle-by-cycle current limiting, OCP, OVP, UVLO, and thermal shutdown |
| **Status** | `Rev A` schematic and layout signed off; awaiting fabrication and bench bring-up |

### Interfaces & Pinout

| Connector | Type | Pinout | Purpose |
| :--- | :--- | :--- | :--- |
| **J1 (`BATT`)** | `XT30PW-M` | `1: GND`, `2: VIN` | 12 V battery power input |
| **J2 (`MOTOR`)** | 2-pin screw terminal | `1: OUT2`, `2: OUT1` | H-bridge outputs to motor leads |
| **J3 (`LOGIC`)** | `1×6` pin header | `1: GND`, `2: EN`, `3: IN2`, `4: IN1`, `5: 3V3`, `6: nFAULT` | Control signals, 3.3 V pull-up rail, and fault feedback to Pico |
| **JP1 (`ISET`)** | 2-pin jumper | `1: ISET`, `2: R3` | Open = fixed `4.0 A` limit; bridged = trimmer-adjustable limit |

### Schematic & Circuit Breakdown

The circuit adapts the MPS `EV6619-Q-00A` evaluation board design to remove the manual DIP switch array, interface cleanly with 3.3 V Pico logic, and fit our XT30 and screw-terminal harness.

<p align="center">
  <img src="images/MP6619GQ_Board_Schematic.svg" alt="MP6619GQ Motor Driver Rev A Schematic" width="760" />
</p>

- **VIN Filter Bank (`C1–C4`, `C8`, `C9`):** Bulk and high-frequency bypass across the 12 V supply using two `100 µF / 35 V` electrolytics (`C1`, `C3` — e.g., Panasonic `EEU-FR1V101`), two `4.7 µF` ceramics (`C2`, `C4`), and two `100 nF` ceramics (`C8`, `C9`) placed directly beside the `VIN` pins.
- **Internal `VCC` LDO Bypass (`C6`):** The `MP6619GQ` generates its own internal `5 V` supply on `VCC`, decoupled to ground with a `1 µF` ceramic (`C6`). The external `3V3` input on `J3` is kept isolated from `VCC` and only powers the `nFAULT` pull-up and status LED so the Pico stays within 3.3 V logic levels.
- **Bootstrap Network (`R2`, `C5`, `R5`, `C7`):** `10 Ω` series resistors and `100 nF` capacitors across `BST1/OUT1` and `BST2/OUT2` support high-side N-MOSFET gate drive up to 100% duty cycle.
- **Digital Input Pull-Downs (`R7–R9`):** `4.7 kΩ` pull-down resistors on `IN1`, `IN2`, and `EN` hold the H-bridge safely disabled whenever the Pico resets or floats its GPIOs.
- **Fault Indicator (`R1`, `D1`, `R13`):** Whenever an over-current event, over-voltage spike, thermal shutdown, or current-limit trip occurs, `nFAULT` (open-drain) is pulled to ground. `R13` (`100 kΩ`) pulls `nFAULT` to `3.3 V` for digital readout on the Pico, while `R1` (`1 kΩ`) and `D1` provide an onboard fault LED.
- **Tunable Current Limiting (`R3`, `RV1`, `R10`, `JP1`):** `LSS` (Low Side Source — the direct connection to the source terminals of the internal M2 and M4 H-bridge MOSFETs) ties into `IFB` across sense resistor `R10` (`R_ISEN = 50 mΩ`). When the voltage on `IFB` exceeds $V_{\text{ITRIP}}$, current limiting trips and runs a shutdown-and-retry sequence (`1 ms` off-time):

$$V_{\text{ITRIP}} = \frac{0.2 \times 40}{R_{\text{ISET}}\ (\text{k}\Omega)}, \qquad I_{\text{LIM}} = \frac{V_{\text{ITRIP}}}{R_{\text{ISEN}}\ (\Omega)}$$

  - **Fixed Default (`JP1` Open):** Leaving `ISET` floating sets the internal default $V_{\text{ITRIP}} = 200\text{ mV}$, giving $I_{\text{LIM}} = 4.0\text{ A}$ — enough headroom for our ~3.5 A per-motor peak target.
  - **Adjustable Mode (`JP1` Bridged):** Connects `R3` (`40.2 kΩ`) in series with the `50 kΩ` analog trimmer (`RV1`) to ground (`40.2 kΩ` to `90.2 kΩ`), allowing the trip point to be dialed between **~3.98 A and ~1.77 A** without swapping resistors.
  - **Sense Resistor Sizing (`R10`):** Per the datasheet, `R10` needs a power rating of at least $2 \times P_{\text{ISEN}} = 2 \times V_{\text{ITRIP}}^2 / R_{\text{ISEN}}$ within `1%` (`1.6 W` minimum at `200 mV` / `50 mΩ`). The board specifies a `3 W`, `1%`, `2512` shunt (Stackpole `CSM2512FT50L0` or Bourns `CRA2512-FZ-R050ELF`).

### PCB Layout

| Top Layer (`F.Cu` + `F.Silkscreen`) | Bottom Layer (`B.Cu` + `B.Silkscreen`) |
| :---: | :---: |
| <img src="images/MP6619GQ_Board_Layout_Front.png" alt="MP6619GQ Top Copper and Silkscreen" width="400" /> | <img src="images/MP6619GQ_Board_Layout_Back.png" alt="MP6619GQ Bottom Copper and Silkscreen" width="400" /> |

- **Power vs. Logic Separation:** High-current battery (`J1`) and motor (`J2`) terminals run along the bottom edge with wide copper pours for `VIN`, `OUT1`, `OUT2`, and `LSS`, while `3.3 V` logic signals (`J3`, pull-downs, and `ISET`) stay grouped along the top.
- **Short Sense Loop:** The `2512` current-sense shunt (`R10`) sits directly off the `LSS` pins with a 6-via ground return cluster right at its ground pad.
- **Thermal Spreading:** A continuous bottom ground plane and stitched via array spread heat from the `3 × 3 mm` `QFN-19` package across the 2-layer, `1 oz` copper stackup.

### Bring-Up Plan

- Fabricate and assemble `Rev A` boards.
- Verify idle current draw, internal `5 V` `VCC` rail regulation, and `EN`/`IN1`/`IN2` truth-table switching on a current-limited 12 V bench supply.
- Sweep `RV1` with `JP1` bridged (and check `JP1` open) to validate `nFAULT` trip thresholds against calculated limits.
- Run sustained-load thermal checks before integrating both driver boards with the main controller PCB.

---

## Board 2: Main Controller PCB — RP2040 Carrier Board (In Progress)

> *Visuals and layout breakdown will be added here once the final Rev A exports are ready.*

The main 2-layer carrier PCB mounts the **Raspberry Pi Pico** with parallel outer breakout rows so extra test points or last-minute wiring changes can be made post-fabrication without cutting traces. Key onboard interfaces include:

- **Raspberry Pi 5 Link (`UART0`):** `GP0` (`TX`), `GP1` (`RX`), and `GND` broken out for host control and computer vision commands.
- **Dual I2C Sensor Buses:** `I2C0` (`GP4`/`GP5`) shared by the `BNO055` IMU (`GP2` reset) and left `VL53L0X` ToF sensor (`GP3` `XSHUT`); `I2C1` (`GP26`/`GP27`) dedicated to the right `VL53L0X` ToF sensor (`GP28` `XSHUT`).
- **5 V-to-3.3 V Encoder Level Shifting:** `SN74LVC125A` quad bus buffer stepping down both Pololu motors' 5 V quadrature encoder channels (`ENC A/B`) into Pico `GP6–GP9`.
- **Dual Motor Driver Control:** Dedicated headers routing `EN`, `IN1`, `IN2`, `3V3`, and `GND` to the left (`GP10–GP12`) and right (`GP19–GP21`) `MP6619GQ` daughterboards.
- **Power Regulation:** `MPM3610` `5 V / 1.2 A` buck converter stepping down the `12 V` LFP battery to feed Pico `VSYS` and both motor encoders.

<!--
When your Main Controller Board images are added to images/, replace this comment block with:

<p align="center">
  <img src="images/Main_Board_3D_View.png" alt="Main Controller Board 3D Render" width="600" />
</p>

### Specifications
| Parameter | Specification |
| :--- | :--- |
| **Dimensions** | `XX mm × XX mm` |
| **Stackup** | 2-layer FR-4, `1 oz` copper |
| **Status** | ... |

### Schematic
<p align="center">
  <img src="images/Main_Board_Schematic.svg" alt="Main Controller Board Schematic" width="760" />
</p>

### PCB Layout
| Top Layer (`F.Cu` + `F.Silkscreen`) | Bottom Layer (`B.Cu` + `B.Silkscreen`) |
| :---: | :---: |
| <img src="images/Main_Board_Layout_Front.png" alt="Main Controller Top Layout" width="400" /> | <img src="images/Main_Board_Layout_Back.png" alt="Main Controller Bottom Layout" width="400" /> |
-->

---

## Repository Structure

```text
NURC-CompAuton-Showcase/
├── README.md
└── images/
    ├── MP6619GQ_Board_3D_View.png
    ├── MP6619GQ_Board_Schematic.svg
    ├── MP6619GQ_Board_Layout_Front.png
    └── MP6619GQ_Board_Layout_Back.png
