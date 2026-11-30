## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** | Vishnu Kumar V | **Reg. No.:** | 26017231 |
|---|---|---|---|
| **Date:** | 27-11-2026 | **Batch / Section:** | 26ODJ153 |

---

## AIM

a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED

| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 1 kΩ | 3 |
| 2 | DC Voltmeter | 0–30 V | 3 |
| 3 | DC Ammeter | 0–0.2 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–30 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |

## THEORY

**Kirchhoff's Voltage Law (KVL):** The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

**Kirchhoff's Current Law (KCL):** The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

## PROCEDURE

### A. Verification of KVL

1. Connect the circuit as shown in the KVL circuit diagram.
2. Ensure that the RPS output is set to zero volts before switching it on.
3. Check that all meters are correctly connected and set to their zero positions.
4. Switch on the RPS and gradually set the required input voltage within the specified range.
5. Measure and record the voltage across each resistor using the voltmeters.
6. Repeat the measurements for different input-voltage values and tabulate the readings.

### B. Verification of KCL

7. Connect the circuit as shown in the KCL circuit diagram.
8. Ensure that the RPS output is set to zero volts before switching it on.
9. Check that all meters are correctly connected and set to their zero positions.
10. Switch on the RPS and gradually set the required input voltage within the specified range.
11. Measure and record the current in each branch using the ammeters.
12. Repeat the measurements for different input-voltage values and tabulate the readings.

## CIRCUIT DIAGRAMS

### A. KVL circuit diagram

![image](https://github.com/vishnukumar74518-cmyk/EXP-1/blob/482e0b71063218671e367bb3854dfc23ca513c0a/WhatsApp%20Image%202026-11-29%20at%2011.30.36%20PM.jpeg)

**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

![image](https://github.com/vishnukumar74518-cmyk/EXP-1/blob/5e8a446a701dd8b93dd7f813f55d634d92722aff/WhatsApp%20Image%202026-11-29%20at%2011.30.40%20PM%20(1).jpeg)

**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

![image](https://github.com/vishnukumar74518-cmyk/EXP-1/blob/b4d508f5a1a57e7f3e9f3eed887c988e8c6887a6/Screenshot%202026-10-09%20160708.png)


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

![image](https://github.com/vishnukumar74518-cmyk/EXP-1/blob/40dac39735343f05e5da214ee17811f4cecb972f/Screenshot%202026-11-29%20233532.png)


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoretical | 100 | 16.68 | 27.8 | 55.6 | 100.05 |
| Practical | 100 | 16.7 | 27.8 | 55.6 | 100.1 |

### B. KCL – Current measurements

| S. No. | Supply voltage Vs (V) | Branch current I1 (A) | Branch current I2 (A) | Branch current I3 (A) | I1 + I2 + I3 (A) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoretical | 52.63 | -1.48 | 1.85 | 0.56 | 
| Practical | 52.6 | 1.58 | 1.05 | 0.53 |

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

![image](https://github.com/vishnukumar74518-cmyk/EXP-1/blob/9d78d252ed6b7aefbf45a3141225fa36a5d82121/WhatsApp%20Image%202026-11-29%20at%2011.30.49%20PM.jpeg)
![image](https://github.com/vishnukumar74518-cmyk/EXP-1/blob/6bd1933118696b5077840033c60ec58c6129cafa/WhatsApp%20Image%202026-11-29%20at%2011.30.49%20PM%20(1).jpeg)

**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

![image](https://github.com/vishnukumar74518-cmyk/EXP-1/blob/e3a68bff1d4b4b3b7aa839fd302a2b4174ea8ea0/WhatsApp%20Image%202026-11-29%20at%2011.30.49%20PM%20(2).jpeg)
![image](https://github.com/vishnukumar74518-cmyk/EXP-1/blob/eccf8a68d3889e021ead08f69fb828cca6a90177/WhatsApp%20Image%202026-11-29%20at%2011.30.49%20PM%20(2).jpeg)

**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
