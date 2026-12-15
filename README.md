# SoX-Lab
This repository contains the development of battery test systems and experimental datasets for SoX estimation. The bench combines a PC control program, an Arduino-based switching controller, in-house constant-current boards and an ST L9961 BMS front end. Its first campaign aged an **unbalanced 5S1P module of 18650 cells** under **random-walk (RW) current profiles**, with periodic reference tests, between 9 August and 22 October 2026. The resulting dataset is openly available on [Zenodo](https://doi.org/10.5281/zenodo.24106127).

<p align="center">
  <img src="docs/images/hw0/01_bench_overview.jpg" width="85%" alt="SoX-Lab test bench overview">
  <br>
  <em>The SoX-Lab bench (December 2026). Back: UPS and DC power supply, wind tunnel with the constant-current boards, Li-ion fire extinguisher. Front: laptop running the control software, BMS evaluation board and the metal safety box that houses the 5S1P module.</em>
</p>

<a id="contents"></a>
## 📑 Contents

- [Videos](#-videos)
- [System at a Glance](#-system-at-a-glance)
- [System Architecture](#-system-architecture)
- [Hardware and Software](#-hardware-and-software)
- [Hardware Evolution and Lessons Learned](#-hardware-evolution-and-lessons-learned)
- [Safety](#-safety)
- [Dataset](#-dataset)
- [Repository Structure](#-repository-structure)
- [Project Road Map](#-project-road-map)
- [Academic Outputs](#-academic-outputs)

## 🎬 Videos

| Test bench in operation | Main ON/OFF relay replaced with a solid-state switch |
| :---: | :---: |
| [![SoX-Lab test bench](https://img.youtube.com/vi/W1_VsY8HAlg/hqdefault.jpg)](https://youtu.be/W1_VsY8HAlg) | [![SoX-Lab solid-state switch update](https://img.youtube.com/vi/3YM8rF6Ua1c/hqdefault.jpg)](https://youtu.be/3YM8rF6Ua1c) |

<p align="right"><a href="#-contents">⬆ Back to Contents</a></p>

## 🧪 System at a Glance

| Item | Value |
| :--- | :--- |
| Device under test | 5S1P module, 5 × Power-Xtra PX18650-20LW (3.7 V, 2000 mAh, 1 C max. discharge), Cell ID 06–10, **no active or passive balancing** |
| BMS / acquisition | ST **L9961** on the STEVAL-L99615C expansion board, stacked on a **NUCLEO-L452RE-P** (STM32L452RE, 512 KB Flash, 160 KB SRAM); the MCU reads the L9961 over I2C |
| Measured signals | Individual cell voltages, pack current (low-side shunt), module surface temperature (10 kΩ NTC on the middle cell) and the L9961 die temperature as ambient reference |
| Sampling period | 1 s |
| Current levels | 7 levels from −1.8 A to +1.8 A in 0.6 A (≈0.3 C) steps |
| Cell voltage window | 3.2 V – 4.2 V, enforced by the L9961 hardware protection |
| Power stage | 14 constant-current boards (7 charge, 7 discharge, ≈0.6 A each, IRFP250N), charge side fed by a DC supply, cooled in a wind tunnel |
| Switching | 16-channel relay module for stage selection, TLP3542 photo-relay board as main ON/OFF switch, 8-channel G3MB-202P SSR board for charge/discharge mode selection |
| Controller | Arduino Uno R3 with prototype shield, custom firmware, PC-link watchdog (emergency stop) |
| Control software | C# WPF application: RW profile generation, live monitoring, logging |
| Reference capacity | XTAR Dragon VP4L Plus (full charge, then 1 A discharge to cut-off), per cell, before each reference test |
| Ambient | Room temperature, 20–25 °C |
| Safety | LiPo Guard bag inside an Altınkaya MM-226 metal box, Magni 404 Li-ion fire extinguisher, detachable terminal blocks, UPS |

<p align="right"><a href="#-contents">⬆ Back to Contents</a></p>

## 🧩 System Architecture

```mermaid
flowchart LR
    GUI["PC: C# WPF control software<br/>RW profile generator, logging"]

    subgraph ACQ["Data acquisition"]
        NUC["NUCLEO-L452RE-P<br/>STM32L452RE"]
        BMS["STEVAL-L99615C<br/>L9961 BMS IC"]
    end

    subgraph CTRL["Switching control"]
        ARD["Arduino Uno R3"]
        RLY["16-ch relay module<br/>stage selection"]
    end

    PSU["DC supply"]

    subgraph TUN["Wind tunnel + fan"]
        CHG["7 × charge stages<br/>≈0.6 A each"]
        DIS["7 × discharge stages<br/>≈0.6 A each"]
    end

    SSR["Mode selection<br/>8-ch G3MB-202P SSR<br/>4 charge + 4 discharge"]
    ONOFF["Main ON/OFF switch<br/>3 × TLP3542 photo-relays"]

    subgraph BOX["Metal box + LiPo bag"]
        PACK["5S1P module<br/>Cell ID 06–10<br/>10 kΩ NTC"]
    end

    GUI -- USB --> ARD
    GUI -- USB --> NUC
    NUC ---|I2C| BMS
    BMS ---|"cell sense lines, NTC, current"| PACK
    ARD --> RLY
    ARD --> SSR
    ARD --> ONOFF
    RLY --> CHG
    RLY --> DIS
    PSU === CHG
    CHG === SSR
    DIS === SSR
    SSR === ONOFF
    ONOFF ===|XT60| PACK
```
Thin arrows are control and data links; thick lines are the power path.

<p align="right"><a href="#-contents">⬆ Back to Contents</a></p>

## 🔧 Hardware and Software
### 1. Power circuit and constant-current boards
<p align="center">
  <img src="docs/images/hw0/11_power_circuit_schematic.png" width="85%" alt="Power circuit of the charge/discharge platform">
  <br>
  <em>Original power circuit of the platform. Relay 1 switches the main current line (CH+ / CH−) and relay 16 selects discharge (DEŞARJ) or charge (ŞARJ). Relays 9–15 switch the charge stages fed from the ~30 V supply, and relays 2–8 switch the discharge stages. Right: the constant-current board. Relays 1 and 16 were later replaced by solid-state switches (section 3).</em>
</p>

Each constant-current board limits its current to about **0.6 A**. A BC546 transistor senses the voltage across a 1 Ω / 2 W resistor and pulls down the gate of an **IRFP250N** MOSFET (TO-247, on a 25 × 34 × 12 mm heatsink), so the current settles at roughly V<sub>BE</sub> / 1 Ω. The board also carries 10 Ω / 11 W and 1 Ω / 1 W series power resistors. Switching boards in parallel through the relay module sets the charge or discharge current in 0.6 A steps; the first dataset uses up to three stages per direction (±1.8 A). The board was designed in KiCad.

<p align="center">
  <img src="docs/images/hw0/12_cc_board_3d.jpg" width="45%" alt="Constant-current board, 3D view">
  <img src="docs/images/hw0/13_cc_board_pcb.png" width="30%" alt="Constant-current board, PCB layout">
  <br>
  <em>Constant-current board: KiCad 3D view and PCB layout.</em>
</p>

### 2. Wind tunnel

The fourteen boards are mounted around a tubular **wind tunnel** with an axial fan at its inlet. The air flow keeps the MOSFETs and power resistors at a stable temperature during RW sessions of about 2500 minutes.

<p align="center">
  <img src="docs/images/hw0/03_wind_tunnel_front.jpg" width="40%" alt="Wind tunnel, front view">
  <img src="docs/images/hw0/04_wind_tunnel_side.jpg" width="40%" alt="Wind tunnel, side view">
  <br>
  <em>Left: the fan, constant-current boards and relay module inside the wind tunnel. Right: side view with the relay module, the SSR board, the TLP3542 switch board and the Arduino controller.</em>
</p>

### 3. Solid-state switching

The two relays that carry the full pack current (relay 1 and relay 16) were replaced with solid-state switches. The reason is explained under [Lesson learned: relay contact force](#lesson-learned-relay-contact-force).

**Main ON/OFF switch (replaces relay 1).** A KiCad-designed board with three **Toshiba TLP3542** photo-relays. Their LED inputs are connected in series, so all three switch together, and their MOSFET outputs are connected in parallel for more current capacity. The outputs conduct in both directions (four-quadrant operation), so the same switch works for charge and discharge.

**Charge/discharge mode selection (replaces relay 16).** An 8-channel **G3MB-202P** photo-thyristor SSR module. Four channels in parallel form the charge path and the other four the discharge path. A **1 Ω series balancing resistor** at each thyristor output makes the parallel channels share the current evenly. A thyristor cannot turn off a DC current by itself, so the current is always interrupted first by the TLP3542 main switch, after which the thyristors turn off.

<p align="center">
  <img src="docs/images/hw0/14_tlp3542_switch_board.jpg" width="35%" alt="TLP3542 main ON/OFF switch board">
  <img src="docs/images/hw0/05_ssr_board.jpg" width="55%" alt="8-channel SSR board with balancing resistors">
  <br>
  <em>Left: TLP3542 main ON/OFF switch board (three photo-relays, inputs in series, outputs in parallel). Right: 8-channel SSR board with the 1 Ω balancing resistors at the outputs, next to the TLP3542 board.</em>
</p>

### 4. Switching controller (Arduino Uno R3)

An **Arduino Uno R3** with a prototype shield runs custom firmware. It receives the switching sequence from the PC over USB and drives the relay module, the TLP3542 switch and the SSR board.

- **Link watchdog.** If the connection to the PC is lost for a set time, the firmware opens all contacts (emergency stop).
- **Supply modification.** The current drawn by the relay boards from the 9 V input overheated the Uno's on-board regulator. The supply was moved to an external **7805** regulator with a **5 W cement resistor** in series. The resistor drops part of the 9 V in proportion to the current drawn, so most of the linear-regulation voltage drop and heat stays on the resistor instead of the regulator. This works because the relay currents and the required regulation range are known.

<p align="center">
  <img src="docs/images/hw0/06_arduino_controller.jpg" width="40%" alt="Arduino Uno R3 controller with 7805 and cement resistor">
  <br>
  <em>Arduino Uno R3 and prototype shield with the 7805 regulator on a heatsink and the 5 W cement resistor.</em>
</p>

### 5. Control software (C# WPF)

A Windows application written in C# (WPF) runs the test and talks to the Arduino firmware over USB.

- **Random-walk profiles.** The level and duration of each step, as well as its parameters, are checked by the operator. The profile is SoC-aware: above 50 % SoC, discharge steps are more likely; below 50 %, charge steps are favoured.
- **SoC tracking.** Each cell's SoC is computed in real time by Coulomb counting, using that cell's own capacity and its latest measured charge efficiency.
- **Voltage limits.** If any cell leaves the 3.2 V – 4.2 V window, the hardware protection opens the circuit. The system stays at open circuit until the current RW period ends, then moves to a new random current level.
- **Operator control.** Live plots of voltage, current, temperature and SoC, a log window, manual override of the parameters, an emergency-stop button and data saving.

<p align="center">
  <img src="docs/images/hw0/16_control_software.png" width="90%" alt="C# WPF control and data acquisition software">
  <br>
  <em>The control and data acquisition software (Turkish user interface).</em>
</p>

### 6. BMS and data acquisition

All voltage, current and temperature data come from the **ST L9961** BMS IC on the STEVAL-L99615C expansion board. ST ships this board with a NUCLEO-G071RB; in SoX-Lab it is stacked on a **NUCLEO-L452RE-P**, which reads the L9961 over I2C. The same board is used to run the PI-TCN SoH model on the microcontroller.

- **Voltage and current.** The L9961 samples the five cell voltages and the pack current synchronously. Because the cells are in series, the current measured on the low-side shunt at the module's negative terminal is common to all cells.
- **Temperature.** A 10 kΩ NTC thermistor on the middle cell gives the module surface temperature. The L9961 measures it ratiometrically, within a ±0.8 % gain error. The L9961's internal die temperature serves as the ambient reference.
- **Protection.** The L9961 disconnects the load and the charger if a cell voltage limit is crossed, if a short circuit occurs, or if a temperature limit is exceeded.

### 7. 5S1P battery module (KiCad)

The battery holder was designed in **KiCad v10.0.4**, following ST's application documents to keep signal noise as low as possible. It holds five 18650 cells in series (Cell ID 06–10) and has:

- a 2-pin power terminal (CH+ / CH−) that goes to an XT60 connector,
- a 4-pin terminal (CH+, B+, B−, CH−) for the BMS board,
- an IDC ribbon connector for the cell-voltage sense lines,
- a 2-pin connector for the NTC probe.

All connections to the bench use detachable terminal blocks, so the module can be disconnected and removed within seconds.

<p align="center">
  <img src="docs/images/hw0/15_5s1p_module_kicad.jpg" width="40%" alt="5S1P module, KiCad 3D view">
  <img src="docs/images/hw0/07_5s1p_module_top.jpg" width="45%" alt="5S1P module, top view">
  <br>
  <img src="docs/images/hw0/08_5s1p_module_side.jpg" width="45%" alt="5S1P module, side view">
  <br>
  <em>The 5S1P module: KiCad 3D view and the assembled board. The NTC probe is fixed to the middle cell with Kapton tape.</em>
</p>

### 8. Reference capacity measurement

Before every reference test, the true capacity of each cell is measured with an **XTAR Dragon VP4L Plus** analyser. It charges the cell to its maximum voltage, then discharges it at 1 A down to the cut-off voltage and reports the capacity in mAh. These values are published as `measured_capacities.csv`. When an RW session is interrupted, each cell is brought back to 100 % SoC with the same device before the test resumes.

<p align="center">
  <img src="docs/images/hw0/10_xtar_capacity_check.jpg" width="35%" alt="XTAR Dragon VP4L Plus capacity measurement">
  <br>
  <em>Per-cell capacity check with the XTAR Dragon VP4L Plus.</em>
</p>

<p align="right"><a href="#-contents">⬆ Back to Contents</a></p>

## 📈 Hardware Evolution and Lessons Learned

Main changes since the first prototype:

| Change | Why |
| :--- | :--- |
| Open-layout prototype (July 2026) | First working version of the bench |
| Main ON/OFF relay replaced with the TLP3542 photo-relay board | Bidirectional solid-state switching of the main current line ([video](https://youtu.be/3YM8rF6Ua1c)) |
| Charge/discharge mode relay replaced with the 8-channel G3MB-202P SSR board (4 + 4 channels, 1 Ω balancing resistors) | Noise from the relay's NC contacts (see below) |
| Arduino supply moved to an external 7805 with a series cement resistor | The on-board regulator overheated under the relay-board current |
| Wind tunnel and fan added | Cooling of the constant-current boards |
| 5S1P module designed as a KiCad PCB | Low-noise, repeatable wiring for the five cells |
| Module placed in a LiPo bag inside a metal box | Containment of a possible thermal runaway and quick evacuation |

### Lesson learned: relay contact force

The mode-selection relay carried the whole pack current. In an electromechanical relay, the normally-closed (NC) contact is held closed only by the return spring, so its contact force can be low while it carries the load current. The problem did not appear in the first runs. After a number of cycles, arcing and contact deformation on the NC contacts began to produce electrical noise (EMI). This noise disturbed the L9961's ADC reference voltages and appeared mainly as oscillations in the temperature channel.

After **2,798 minutes** of RW operation, the switching relays in the current path were replaced with solid-state switches, and these events became rare. All affected intervals are flagged in `noise_flags.csv` in the dataset. We kept them in the data because they are real examples of contact faults that a BMS can meet in the field.

<p align="right"><a href="#-contents">⬆ Back to Contents</a></p>

## 🧯 Safety

SoX-Lab is a research prototype. If you build something similar, do it at your own risk and follow the cell manufacturer's limits.

- **Electrical protection.** The L9961 opens the circuit on cell over- or under-voltage, short circuit and over-temperature. The Arduino opens all contacts if the PC link is lost, and the software has an emergency-stop button.
- **Conservative currents.** Currents stay within ±1.8 A (≈0.9 C), below the cells' 1 C maximum.
- **First barrier.** During tests the module sits in a fire-resistant fibreglass **LiPo Guard** bag, which suppresses flames and prevents external short circuits.
- **Second barrier.** The bag is placed inside an **Altınkaya MM-226** modular metal box. The box gives mechanical protection if a cell vents violently, and its thermal mass delays the heating of the outer surface. Its handle makes it easy to carry the module out of the lab quickly.
- **Quick isolation.** Detachable terminal blocks let the module be disconnected from the bench within seconds.
- **Fire fighting.** A **Magni 404** spray made for lithium-ion battery fires is kept next to the bench.
- **Power continuity.** A UPS protects long sessions against power cuts.

<p align="center">
  <img src="docs/images/hw0/09_lipo_bag_bms_board.jpg" width="60%" alt="LiPo bag and BMS evaluation board">
  <br>
  <em>The module in its LiPo bag, connected to the L9961 evaluation board.</em>
</p>

<p align="right"><a href="#-contents">⬆ Back to Contents</a></p>

## 📊 Dataset

**Random Walk Ageing Dataset for Unbalanced 5S1P Lithium-Ion Battery Modules (v1.0.0)**, DOI: [10.5281/zenodo.24106127](https://doi.org/10.5281/zenodo.24106127), CC BY 4.0.

| File | Content |
| :--- | :--- |
| `5S1P_Battery_Ageing_Dataset.parquet` | Merged RW and REF telemetry: `Cell_ID`, `Data_Type`, `Test_Type`, `LVL`, `RWE_Step`, `RelativeTime`, `voltage`, `current`, `temperature` |
| `RW.zip`, `REF.zip` | Raw CSV logs of the random-walk and reference tests |
| `measured_capacities.csv` | Per-cell capacity measured with the XTAR analyser |
| `noise_flags.csv` | Intervals with measurement anomalies or noise |
| `ReadMe.Rmd` / `.html` / `.pdf` | Full documentation of the protocol and files |

## 🗂 Repository Structure

```
SoX-Lab/
├── docs/images/hw0/   Photos, schematics and screenshots used in this README
├── LICENSE
└── README.md
```

<p align="right"><a href="#-contents">⬆ Back to Contents</a></p>

## 📅 Project Road Map

| Phase / Task                                                                                                   |     Status     | Priority | Target Date    |
| :------------------------------------------------------------------------------------------------------------- | :------------: | :------: | :------------- |
| **V0.1 Background and Motivation (2026)**                                                                      |                |          |                |
| Develop an experimental test bench to investigate the aging process of lithium-ion batteries.                  | 🟢 Completed  |   High   | September 2026 |
| Create 5S1P battery pack datasets via measuring ST L9961 BMS IC (random walk process for SoX ML applications). | 🟢 Completed  |   High   | October 2026   |
| Create a report for the experimental test bench system.                                                        | 🟢 Completed |  Medium  | TBD            |
| **V1.0 First Update for Active Load System (2027)**                                                            |                |          |                |
| Integrate the first battery cycler system for an easily adaptable architecture.                                | 🔴 Not Started |   TBD    | 2027           |
| Create 5S1P battery pack datasets 2 (with passive voltage balancing)                                           | 🔴 Not Started |   TBD    | 2027           |

<p align="right"><a href="#-contents">⬆ Back to Contents</a></p>

## 🎓 Academic Outputs

* **1 December 2026** — *Physics-informed deep learning models for real-time state of health estimation of lithium-ion batteries*, **Journal of Power Sources** (Elsevier / ScienceDirect), DOI: [`10.1016/j.jpowsour.2026.241122`](https://doi.org/10.1016/j.jpowsour.2026.241122).
* **15 November 2026** — *Random Walk Ageing Dataset for Unbalanced 5S1P Lithium-Ion Battery Modules (v1.0.0)* [Dataset], **Zenodo**, DOI: [`10.5281/zenodo.24106127`](https://doi.org/10.5281/zenodo.24106127).
* **23–24 May 2025** — *Machine Learning-Based Battery State of Health Prediction Using Discharge Voltage*, **2025 7th International Congress on Human-Computer Interaction, Optimization and Robotic Applications (ICHORA)** (IEEE Xplore), DOI: [`10.1109/ICHORA65333.2025.11017233`](https://doi.org/10.1109/ICHORA65333.2025.11017233).

<p align="right"><a href="#-contents">⬆ Back to Contents</a></p>