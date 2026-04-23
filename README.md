# SAR ADC Transistor-Level Implementation

## Project Overview
This project involves the design and verification of a complete **SAR ADC** system. Each component was designed from the transistor level using **NMOS and PMOS** devices, integrated into sub-modules, and finally combined into a fully functional 4-bit.

### System Architecture
The SAR ADC consists of the following core blocks:
* **Sample and Hold (S/H):** Captures and holds the input analog voltage.
* **Comparator:** Compares the sampled input voltage with the DAC output.
* **Successive Approximation Register (SAR):** Logic that performs the binary search algorithm.
* **Digital-to-Analog Converter (DAC):** Converts the SAR's digital guess back into an analog voltage for comparison.

## Component Implementation

### 1. Logic Gates (NOT & NAND3)
* **NOT Gate:** Implemented using a symmetric CMOS structure.
    * **NMOS:** $W=30\mu m, L=0.3\mu m$.
    * **PMOS:** $W=60\mu m, L=0.3\mu m$.
* **NAND3 Gate:** A three-input NAND gate implemented with symmetric CMOS to maintain logical consistency.

### 2. D-Flip-Flop (DFF)
A **Positive Edge Triggered DFF with Reset and Set** was implemented.
* **Design:** Composed of `NAND3` and `NOT` gates.
* **Functionality:** Data is transferred only on the rising clock edge when `Reset/Set` are inactive ('0').
* **A-syncronic RESET:** When the input `RESET` is `1` The `Output D`  will be `0`

### 3. Analog Switch (Transmission Gate)
To build the `DAC` and `S/H`, a single switch was implemented using a parallel NMOS/PMOS pair to ensure full voltage swing ($V_{IN}$ to $V_{OUT}$).

### 4. Digital-to-Analog Converter (DAC)
* **4-Bit versions:** Built using a binary-weighted resistor network and the custom analog switches.
* **Reference Voltage ($V_{REF}$):** Set to $5V$.
* **Theoretical LSB:** Calculated as $V_{LSB} = \frac{V_{REF}}{2^N}$.

### 5. Sample and Hold (S/H)
* The circuit uses a sampling capacitor ($C_1 = 1nF$) and buffers ($U_1, U_3$) to prevent loading.
* **Sampling Time:** Set to $5\tau$ to ensure the capacitor charges fully (where $\tau$ is the RC time constant).

## Performance & Simulation Results

The system was verified using DC input voltages to compare theoretical results against LTspice simulations.

### DC Accuracy Test ($V_{REF}=5V, N=4$)
| Input $V_{IN}$ | Theoretical Binary | Simulation $V_{OUT}$ | Error ($\Delta V$) |
| :--- | :--- | :--- | :--- |
| $1V$ | $(0011)_2$ | $936.32mV$ | $1.18mV$ |
| $2V$ | $(0111)_2$ | $2.182V$ | $5.5mV$ |
| $3V$ | $(1010)_2$ | $2.797V$ | $15.5mV$ |
| $4V$ | $(1101)_2$ | $4.0434V$ | $19.2mV$ |
| $4.5V$ | $(1111)_2$ | $4.667V$ | $20.5mV$ |

## Challenges & Troubleshooting
* **Timing Issues:** LTspice encountered time-step errors in the full system simulation; resolved by adjusting simulation settings and adding small capacitors to stabilize nodes.
* **SAR Instability:** Unused Set/Reset pins on DFFs were tied to '0' to prevent floating inputs and logical errors.
* **S/H Voltage Clipping:** Transistors were initially saturating; increased gate pulse voltages to ensure they stayed in the Ohmic region for accurate sampling
