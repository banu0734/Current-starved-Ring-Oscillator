# Current Starved Ring Oscillator

This repository presents the **design, simulation, and analysis** of a **Current Starved Ring Oscillator (CSRO)** — a power-efficient alternative to the conventional ring oscillator.  
By introducing current-limiting transistors in each inverter stage, this design achieves **significant power savings** while maintaining oscillatory behavior across various process corners.

---

## 🧠 Table of Contents
- [Overview](#overview)
- [Theory of Operation](#theory-of-operation)
- [Construction](#construction)
- [Working Principle](#working-principle)
- [Simulation & Results](#simulation--results)
- [Frequency and Power Analysis](#frequency-and-power-analysis)
- [Advantages](#advantages)
- [Applications](#applications)
- [Tools & Technology](#tools--technology)
- [Conclusion](#conclusion)
- [Author](#author)

---

## 🔍 Overview

The **Ring Oscillator** is a simple feedback-based oscillator made up of an **odd number of inverters** connected in a closed loop.  
It oscillates because the signal continuously inverts and propagates through the delay of each stage, forming a periodic waveform.

The **Current Starved Ring Oscillator (CSRO)** modifies this structure by adding **current-limiting transistors** to each inverter stage. This “starves” each inverter of current, allowing control over the **oscillation frequency** and **power dissipation**.

---

## 📘 Theory of Operation

In a standard ring oscillator:
- The oscillation frequency `f` is inversely proportional to the propagation delay.
- The number of inverter stages must be **odd** to ensure proper feedback and oscillation.

The formula for oscillation frequency:
\[
f = \frac{1}{2 \times N \times t_p}
\]
Where:  
- \( N \) = Number of stages  
- \( t_p \) = Propagation delay per inverter  

In the **current-starved configuration**, each inverter’s supply and ground currents are controlled by additional MOS transistors.  
This reduces \( t_p \), hence adjusting **frequency** and **power consumption** dynamically.

---

## ⚙️ Construction

### 🔹 Normal Ring Oscillator
- Built using an odd number (3, 5, 7, …) of CMOS inverters
- One inverter can be replaced with a **NAND gate** for enable/disable functionality
- Power drawn depends on switching activity and load capacitance

### 🔹 Current Starved Ring Oscillator
- Each inverter is “starved” by a **PMOS and NMOS transistor**
- The current through these transistors is controlled by a **bias voltage**
- Provides precise frequency control and lower power consumption

**Block Diagram:**


---

## ⚡ Working Principle

1. The input of the first inverter is connected to the output of the last inverter, forming a loop.
2. Due to an **odd number of inversions**, the signal toggles continuously.
3. In the current-starved version, current sources (transistors) limit the current supplied to each inverter.
4. This **reduces switching speed** and **lowers power**.
5. The biasing current directly affects the **frequency** of oscillation.

---

## 📈 Simulation & Results

Simulation was performed using **Cadence Virtuoso** with **Spectre Simulator** under different process corners.

### 🧩 Output Waveform – Normal Ring Oscillator
- Continuous oscillations
- High amplitude and power consumption
- Faster frequency response

### 🧩 Output Waveform – Current Starved Ring Oscillator
- Stable oscillation
- Controlled amplitude and frequency
- Significantly reduced power usage

---

## 📊 Frequency and Power Analysis

### Output Frequency (Based on Process Corners)

| Process Corner | Frequency  |
|----------------|-------------|
| FAST-FAST (FF) | 13.15 kHz   |
| NOMINAL-NOMINAL (TT) | 9.9 kHz    |
| SLOW-SLOW (SS) | 331.7 kHz  |
| SLOW-FAST (SF) | 9.5 kHz    |
| FAST-SLOW (FS) | 8.9 kHz    |

### Power Consumption Comparison

| Oscillator Type             | Power Consumption |
|-----------------------------|------------------:|
| Normal Ring Oscillator      | 22.4 W/s          |
| Current Starved Ring Oscillator | 0.34 W/s       |

> **Observation:**  
> Since Power (P) ∝ Current (I), reducing current results in lower power.  
> The CSRO effectively minimizes power while sustaining oscillation.

---

## ✅ Advantages

- ⚡ **Low Power Consumption**
- 🌀 **Frequency Control** via bias voltage
- 🧠 **Simple Design** and easy to integrate in CMOS
- 🔄 **Process Variation Tolerance**
- 🔋 **Ideal for Low-Power Applications**

---

## 🚀 Applications

- 🔹 Clock generation circuits  
- 🔹 Voltage Controlled Oscillators (VCOs)  
- 🔹 Phase-Locked Loops (PLLs)  
- 🔹 Random Number Generators (RNGs)  
- 🔹 On-chip Process Monitors  
- 🔹 Low-Power Sensor Nodes  

---

## 🧰 Tools & Technology

- **Design Tool:** Cadence Virtuoso  
- **Simulator:** Spectre  
- **Technology:** 90nm / 180nm CMOS  
- **Language:** Verilog / SPICE Netlist  

---

## 🔚 Conclusion

The **Current Starved Ring Oscillator** provides:
- Lower power operation compared to standard ring oscillators  
- Adjustable frequency using bias current control  
- Stable oscillation across different process corners  

This makes it an efficient and reliable solution for **low-power VLSI system design** and **on-chip clock generation**.

---

##  Author

**M. Banu Shree**  
 [banushree1823@gmail.com](mailto:banushree1823@gmail.com)  

