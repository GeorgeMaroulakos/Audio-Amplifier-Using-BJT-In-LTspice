# AudioAmp

An analog audio power amplifier hardware design project, complete with schematic capture files for circuit simulation and visual references.

---

## Features & Key Components

The project implements a discrete transistor-based audio amplifier stage utilizing complementary symmetry and feedback configuration. Key semiconductor and passive components identified in the design include:

* **Output Stage Transistors:** 
  * NPN: `2SD2673` (`Q1`)
  * PNP: `2SB1708` (`Q2`)
* **Driver & Input Stage Transistors:** 
  * `BC547B` (`Q3`, NPN)
  * `BC557B` (`Q4`, PNP)
  * `Q5` (NPN)
* **Diodes:** `1N4148` (`D1`, `D2`) for biasing/protection.
* **Passive Elements:** Precision emitter resistors (`0.22Ω`), load resistor (`8Ω` model), various decoupling capacitors (`100µF`, `100nF`), and biasing resistors.
* **Power Supplies:** Configured dual-rail voltage sources (`V1`, `V2` at ±15V).

---

## Project Structure

```text
AudioAmp/
│
├── images/
│   ├── Screenshot 2026-12-19 155412.png    # Circuit layout / simulation preview 1
│   └── Screenshot 2026-12-19 155516.png    # Circuit layout / simulation preview 2
│
├── schematics/
│   └── AudioAmp.asc                        # LTspice schematic source file
│
└── README.md                               # Project documentation
```

---

## How to Run / Open / Simulate

To view and simulate the circuit schematic:

1. **Prerequisites:** Ensure you have **LTspice** (or a compatible SPICE circuit simulator supporting LTspice `.asc` netlists) installed on your system.
2. **Open the Schematic:** 
   * Navigate to the `schematics/` directory.
   * Open `AudioAmp.asc` using LTspice.
3. **Run Simulation:**
   * Click the **Run** icon (or press `Alt + R`) in LTspice to execute the transient/AC analysis.
   * Probe nodes across the circuit (such as the output across load resistor `R7`) to observe signal amplification and waveform behavior.