## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** | Nitthesh sai | **Reg. No.:** | 26009109 |
|---|---|---|---|
| **Date:** | 5-12-2026 | **Batch / Section:** | 1 |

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

<img width="1847" height="2919" alt="image" src="https://github.com/user-attachments/assets/3a465a3c-4a6c-467c-99f4-704c646108a8" />


### B. KCL circuit diagram

<img width="2108" height="2734" alt="image" src="https://github.com/user-attachments/assets/b97eedbf-244a-492a-97ad-1ba97d4e0e1e" />


## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="1915" height="1005" alt="image" src="https://github.com/user-attachments/assets/cfb1ff76-a2cd-4886-ac4b-caf79e5cd567" />


### B. KCL simulation

<img width="1497" height="901" alt="image" src="https://github.com/user-attachments/assets/0652925d-a6f9-4966-b53a-c31a849909df" />


## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

<img width="1143" height="3210" alt="image" src="https://github.com/user-attachments/assets/9f476c20-558a-4dd5-8869-d25e0ba6f9ea" />


### B. KCL – Current measurements

<img width="1219" height="2929" alt="image" src="https://github.com/user-attachments/assets/743f625c-3da2-412f-a83d-85ff336ea916" />


## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="1600" height="1267" alt="image" src="https://github.com/user-attachments/assets/a64fac77-73de-4284-8e0f-3fc9533aa09a" />

<img width="920" height="313" alt="image" src="https://github.com/user-attachments/assets/89694489-2cc5-4719-aa11-692ba70a474e" />

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="920" height="1279" alt="image" src="https://github.com/user-attachments/assets/5efb81b2-f4a6-44ea-b884-22caa83410a8" />

<img width="1600" height="1124" alt="image" src="https://github.com/user-attachments/assets/23cdd80c-4f62-4435-ba33-b3fcff4f899c" />



## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
