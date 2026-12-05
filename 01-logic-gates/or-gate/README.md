# OR gate with two inputs

<table align="center" border="0" cellpadding="8">
  <!-- Row 1: The Images (Centred Vertically) -->
  <tr valign="middle">
    <td align="center" width="50%">
      <img src="./or-gate-schematic.png" alt="OR Gate Schematic" width="100%">
    </td>
    <td align="center" width="50%">
      <img src="./or-gate-circuit.jpeg" alt="OR Gate Circuit" width="100%">
    </td>
  </tr>
  <!-- Row 2: The Captions (Locked in Horizontal Alignment) -->
  <tr valign="top">
    <td align="center">
      <sub><b>Figure 1:</b> OR Gate Schematic</sub>
    </td>
    <td align="center">
      <sub><b>Figure 2:</b> OR Gate Circuit</sub>
    </td>
  </tr>
</table>


---


## 1. Circuit Description

This circuit is an implementation of an OR gate using two NPN transistors in parallel. Current comes from the $\text{+5V}$ rail through the current-limiting resistor $R_{1}$ and the red LED $D_{1}$, but gets blocked from reaching GND by those two parallel-connected transistors $Q_{1}$, $Q_{2}$. For the LED to light up, either transistor needs to act as a closed switch. For that to happen, either `Input_A` or `Input_B` must receive a HIGH signal $(\text{+5V})$ through their respective base current-limiting resistors $R_{2}$, $R_{3}$ so the transistors saturate and let current through, completing the circuit. But, if both `Input_A` and `Input_B` are connected to LOW $(\text{GND})$, both transistors act as an open switch, breaking the circuit and keeping the LED dark.


---


## 2. Truth Table
The table below shows the logic values of the circuit relative to each input's state.

| Case | `Input_A` | `Input_B` | Output (LED) |
| :---: | :---: | :---: | :---: |
| **Case 1** | 0 $(\text{GND})$ | 0 $(\text{GND})$ | 0 (LOW) |
| **Case 2** | 0 $(\text{GND})$ | 1 $(\text{+5V})$ | 1 (HIGH) |
| **Case 3** | 1 $(\text{+5V})$ | 0 $(\text{GND})$ | 1 (HIGH) |
| **Case 4** | 1 $(\text{+5V})$ | 1 $(\text{+5V})$ | 1 (HIGH) |


---


**Logic 0 (LOW):**
* **Case 1:** `Input_A` is connected to $\text{GND}$ (0) and `Input_B` is connected to $\text{GND}$ (0).

**Logic 1 (HIGH):**
* **Case 2:** `Input_A` is connected to $\text{GND}$ (0) and `Input_B` is connected to $\text{+5V}$ (1).
* **Case 3:** `Input_A` is connected to $\text{+5V}$ (1) and `Input_B` is connected to $\text{GND}$ (0).
* **Case 4:** `Input_A` is connected to $\text{+5V}$ (1) and `Input_B` is connected to $\text{+5V}$ (1).


---


## 3. Circuit Calculations
* **$V_{D} \approx 2.0\text{V}$**: Forward voltage drop across the red LED $(D_{1})$.
* **$V_{CE(sat)} \approx 0.2\text{V}$**: Collector-Emitter saturation voltage for transistors $(Q_{1}, Q_{2})$.
* **$V_{BE} \approx 0.7\text{V}$**: Base-Emitter forward voltage drop in saturation mode.
* **$h_{FE(min)} = 420$**: Minimum DC current gain of the BC547C transistors in the active region.

### 3.1 Main Branch Output Current $(I_{R_{1}})$

$$V_{R_{1}} = V_{CC} - V_{D} - V_{CE(sat)} \iff V_{R_{1}} = 5.0\text{V} - 2.0\text{V} - 0.2\text{V} = 2.8\text{V}$$

$$I_{R_{1}} = \frac{V_{R_{1}}}{R_{1}} = \frac{2.8\text{V}}{270\Omega} \approx 0.01037\text{A} = 10.37\text{mA}$$

### 3.2 Base Input Current $(I_{R_{2}}, I_{R_{3}})$

**Left Transistor $(Q_{1})$:**

$$V_{R_{2}} = V_{CC} - V_{BE} \iff V_{R_{2}} = 5.0\text{V} - 0.7\text{V} = 4.3\text{V}$$

$$I_{R_{2}} = \frac{V_{R_{2}}}{R_{2}} = \frac{4.3\text{V}}{20\text{k}\Omega} \approx 0.000215\text{A} = 215\mu\text{A}$$

**Right Transistor $(Q_{2})$:**

$$V_{R_{3}} = V_{CC} - V_{BE} \iff V_{R_{3}} = 5.0\text{V} - 0.7\text{V} = 4.3\text{V}$$

$$I_{R_{3}} = \frac{V_{R_{3}}}{R_{3}} = \frac{4.3\text{V}}{20\text{k}\Omega} \approx 0.000215\text{A} = 215\mu\text{A}$$

### 3.3 Saturation Verification

To guarantee full saturation of both transistors to provide reliable switches, the base currents must satisfy $I_{B} \ge \frac{I_{C}}{\beta}$.

$$I_{B(min)} = \frac{I_{R_{1}}}{\beta} = \frac{10.37\text{mA}}{420} \approx 0.00002469\text{A} = 24.69\mu\text{A}$$

Since both $I_{R_{2}}$ and $I_{R_{3}}$ $(215\mu\text{A})$ exceed $I_{B(min)}$ by roughly **9 times** (overdrive factor), both $Q_{1}$ and $Q_{2}$ are driven into saturation. In saturation the collector current is set by $R_{1}$ and the LED, not by $\beta$, so the actual current ratio is the forced beta:

$$\beta_{forced} = \frac{I_{C}}{I_{B}} = \frac{10.37\text{mA}}{0.215\text{mA}} \approx 48$$

### 3.4 Maximum Supply Current

Maximum supply current occurs when both transistors are simultaneously saturated: `Input_A` $\text{+5V}$ (1) and `Input_B` $\text{+5V}$ (1)

$$I_{GND} = I_{R_{1}} + I_{R_{2}} + I_{R_{3}} \iff I_{GND} = 10.37\text{mA} + 0.215\text{mA} + 0.215\text{mA} = 10.80\text{mA}$$
