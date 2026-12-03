## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** | **Mohanan M** | **Reg. No.:** | **26011675** |
|---|---|---|---|
| **Date:** | **03-12-2026**| **Batch / Section:** | **19EE305-260DJ166**|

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

<img width="1186" height="374" alt="KVL" src="https://github.com/user-attachments/assets/ac1448fb-5a8a-4375-8bcd-e644da2bd4df" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1214" height="565" alt="KCL" src="https://github.com/user-attachments/assets/d7a595e2-19ea-499b-b2d2-e07d1c298d71" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation
<img width="1917" height="1020" alt="Screenshot 2026-10-05 103802" src="https://github.com/user-attachments/assets/26155335-214f-42bf-a02e-bd9e34a519e7" />



**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation
<img width="1103" height="672" alt="Screenshot 2026-10-05 110459" src="https://github.com/user-attachments/assets/7765f1b3-4061-40da-b48e-a0e5c94dcfaf" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|**KCL**|**I30**|**I50**|**I100**|**VA**|
| Theoritical | **-1.58**| **1.05**|**0.53** |**52.63**|
| Practical |**0.556** |**16.68** |**27.8** |**55.6** |**100** |

### B. KCL – Current measurements


## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="1231" height="1600" alt="WhatsApp Image 2026-12-03 at 7 13 26 PM" src="https://github.com/user-attachments/assets/cf471cc8-8abd-4ae6-a599-58c12c32c7e9" />

<img width="1236" height="684" alt="12" src="https://github.com/user-attachments/assets/e4412090-8340-4d15-a8d4-1e2ec30484ef" />


**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1236" height="893" alt="13" src="https://github.com/user-attachments/assets/5f9c42c4-bb90-4c94-a209-f92c70ebd640" />

<img width="1231" height="1600" alt="3" src="https://github.com/user-attachments/assets/993bc225-dac6-4c5e-b3e9-d4b0dde4a4b4" />

**Figure 6:** KCL calculation

## RESULT


Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
