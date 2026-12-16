# Automated Flood-Protection Canal Bridge (1:100 Scale Prototype)

**Role:** Electronics & Control Circuit Lead (6-Member Engineering Team)  
**Key Skills:** Analog Circuit Design, Low-Side BJT Switching, Relay Isolation, Hardware Fault-Finding, Technical Documentation

## Overview
An automated 1:100 scale moveable canal bridge (`25 cm × 5 cm`, representing a `25 m × 5 m` full-scale span) designed to prevent flood damage without using microcontrollers or programmable logic. When rising water bridges two threshold conductor probes, an analog transistor-relay circuit triggers a `3.0 V` DC motor to elevate the bridge deck and automatically cuts power via a magnetic reed switch once the deck reaches its safe upper clearance.

---

## Circuit Architecture & Schematic

![Flood-Detection and Limit-Control Schematic](images/schematic.png)

### How It Works
1. **Threshold Water Sensing & Voltage Divider:** Two `220 Ω` resistors (one in series with the conductor probes and one pull-down resistor to `0 V`) form a 1:1 voltage divider feeding the base of a `2N2222A` NPN transistor. When dry, the pull-down resistor holds the base firmly at `0.00 V` to prevent false triggers. When water bridges the probes, the divider supplies `~1.50 V` (`> 0.7 V` saturation threshold), switching the transistor ON.
2. **Low-Side Relay Drive & Flyback Protection:** The saturated `2N2222A` sinks current from the `3.0 V` `JQC-3F` relay coil to ground, closing the `COM`–`NO` contacts to power the DC motor. A `1N4007` flyback diode placed in reverse parallel across the coil safely dissipates inductive voltage spikes when the relay switches off.
3. **Non-Contact Top-Limit Cut-Off:** To prevent motor overrun and structural damage, a normally open (`NO`) magnetic reed switch is wired between the `2N2222A` base and `0 V` ground. When a magnet on the rising bridge deck reaches the upper limit, the reed switch closes and pulls the base to `0.00 V`, de-energizing the relay immediately without interrupting the high-current motor rail or short-circuiting the `3.0 V` supply.

---

## Bill of Materials (Control Subsystem)

| Component | Part / Value | Function in Circuit |
| :--- | :--- | :--- |
| **Power Supply** | `3.0 V` DC | Powers both the sensing divider and the DC lift motor |
| **NPN Transistor** | `2N2222A` | Low-side switch driving the relay coil from low-current probe input |
| **Electromechanical Relay** | `JQC-3F` (`3.0 V` Coil, SPDT) | Isolates control logic and switches motor power (`COM` $\rightarrow$ `NO`) |
| **Flyback Diode** | `1N4007` | Protects transistor collector from inductive kickback across relay coil |
| **Limit Sensor** | 3-Wire Magnetic Reed Switch (`NO`) | Pulls transistor base to `0 V` at upper deck limit to stop motor overrun |
| **Resistors (×2)** | `220 Ω` | Forms `1.50 V` base divider and pull-down stability path |
| **Actuator** | `3.0 V` DC Motor | Elevates the `25 cm × 5 cm` moveable bridge deck |

---

## Bench Verification & Testing

![Labeled Breadboard Prototype](images/breadboard.jpg)

Prior to connecting the mechanical drive, the breadboard circuit was verified in stages using a `3.0 V` bench supply and a digital multimeter across the relay's `NO` output:

| Test Condition | Probe State | Magnet Position | Relay `NO` Output | Motor Behavior |
| :--- | :--- | :--- | :--- | :--- |
| **1. Idle / Normal Water Level** | Separated (Open) | Away from sensor | `0.00 V` | Stationary (Off) |
| **2. Flood Trigger** | Bridged (Closed) | Away from sensor | `3.00 V` | Active (Elevating deck) |
| **3. Safe Upper Limit Reached** | Bridged (Closed) | Adjacent to reed switch | `0.00 V` | Instant cut-off (Stopped) |

---

## Engineering Limitations & Full-Scale Upgrades
* **Bidirectional Lowering:** The current SPDT relay supports single-direction lift only. Full-scale automated descent once floodwaters recede requires a **DPDT polarity-reversing relay** paired with a **lower-limit magnetic reed switch**.
* **Natural River Water Conductivity:** While `220 Ω` resistors work reliably for direct metal-probe contact in bench testing, natural river water has significantly higher electrical resistance. Increasing the pull-down resistor to **`100 kΩ`** would raise input sensitivity enough to saturate the transistor reliably in real river conditions.
