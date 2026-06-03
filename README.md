# Two-Stage Operational Transconductance Amplifier (OTA) Design

A comprehensive hand-design and simulation of a Two-Stage Operational Transconductance Amplifier (OTA) implemented in **TSMC 180nm CMOS technology** using a 1.8V supply. This project balances hand-calculated theoretical estimates with iterative SPICE simulation tuning to achieve a target DC open-loop gain of $\ge$ 40dB, configured as a non-inverting closed-loop amplifier with a gain of 2.

---

## 📌 Design Specifications & Constraints

### 1. Technology Parameters (TSMC 180nm Model File)
* **Supply Voltage ($V_{DD}$):** $1.8\text{ V}$
* **Minimum Dimensions:** $L_{min} = 0.18\,\mu\text{m}$, $W_{min} = 0.27\,\mu\text{m}$
* **NMOS Parameters:** $V_{Tn} = 0.37\text{ V}$, $\mu_n C_{ox} = 230\,\mu\text{A/V}^2$
* **PMOS Parameters:** $V_{Tp} = 0.39\text{ V}$, $\mu_p C_{ox} = 100\,\mu\text{A/V}^2$

### 2. Target Performance Objectives
* **Open-Loop DC Gain ($A_v$):** $\ge 40\text{ dB}$
* **Closed-Loop Configuration:** Non-inverting amplifier, $\text{Gain} = 2$
* **Biasing Constraint:** No ideal tail current sources allowed. A single ideal reference current source restricted to $\frac{1}{10}\times$ the input differential pair tail current ($I_{tail}$) must be used to drive a practical bias generation network.
* **Initial Assumption:** Gate overdrive voltage ($V_{ov} = V_{GS} - V_T$) assumed at $200\text{ mV}$ for baseline calculations.

---

## 📐 Circuit Topology & Transistor Mapping

The architecture consists of a 7-transistor grid mapped exactly as follows:

| Transistor ID | Functional Role |
| :--- | :--- |
| **M0** | Input stage practical tail current source |
| **M1, M2** | Input differential pair |
| **M3, M4** | Active current mirror load for the first stage |
| **M5** | Second-stage common-source amplifier |
| **M6** | Second-stage active current source load |
| **M_bias** | Diode-connected reference transistor for the bias network |

---

## 🚀 Design Workflow

```mermaid
flowchart TD
    A[Hand-Calculations & Aspect Ratios] --> B[Implement Bias Network 1/10th Itail]
    B --> C[Run DC Operating Point Simulation]
    C --> D[Extract Small-Signal Parameters gm, ro]
    D --> E[Fine-Tune MOSFET Sizes & Bias Currents]
    E --> F[Validate Closed-Loop Transient Response]
