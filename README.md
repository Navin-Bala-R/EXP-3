## EXPERIMENT NO. 3 – STAIRCASE WIRING

| **Name:** |Navin Bala R | **Reg. No.:** |26007292 |
|---|---|---|---|
| **Date:** | 6/12/2026| **Batch / Section:** | |

---

## AIM

To control the status of the given lamp by using two-way switches.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range / Type | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Incandescent lamp | 60 W | 1 No. |
| 2 | Lamp holder | Pendant type | 1 No. |
| 3 | SPDT switch | 230 V, 5 A | 2 Nos. |
| 4 | Wires | 1/18" | As required |
| 5 | PVC pipe | 1/4" | As required |
| 6 | Wooden board | — | 1 No. |
| 7 | Round block | — | 1 No. |
| 8 | Simulation software | Proteus Design Suite | 1 |

## THEORY

- A two-way switch is installed near the first step of the stairs. The other two-way switch is installed at the upper part where the stairs end.
- The light point is provided between the first and last stair at an adequate location and height. If the light is switched on by the lower switch, it can be switched off by the switch at the top, or vice versa.
- The circuit can also be used in places like a bedroom, where the person need not walk back to the place from where the light was switched on in order to switch it off.
- Two numbers of two-way switches are used for this purpose. The supply is given to the switch at the short-circuited (common) terminal.
- The connection to the light point is taken from the similar short-circuited (common) terminal of the second switch. The other two independent terminals of each switch are connected through cables.

## PROCEDURE

1. Place the accessories on the wiring board as per the circuit diagram.
2. Place the PVC pipe and insert two wires into the PVC pipe.
3. Take one wire; connect one end to the phase side and the other end to the middle (common) point of SPDT switch 1.
4. The upper point of SPDT switch 1 is connected to the lower point of SPDT switch 2.
5. The lower point of SPDT switch 1 is connected to the upper point of SPDT switch 2.
6. Another wire is taken through the PVC pipe, and the middle (common) point of SPDT switch 2 is connected to one end of the lamp holder.
7. The other end of the lamp holder is connected to the neutral line.
8. Screw the accessories on the board and switch on the supply.
9. Test the circuit for all possible combinations of switch positions.

## A. DIRECT CONNECTION

### Circuit diagram


<img width="1133" height="642" alt="Screenshot 2026-12-06 111620" src="https://github.com/user-attachments/assets/f1df0cc4-8759-4d10-b43d-aca38a664e00" />



### Tabulation 1: Truth table – direct connection

*Enter the switch position as UP / DOWN (or 1 / 0) and the lamp status as ON / OFF for each combination.*

| S. No. | Switch S1 position | Switch S2 position | Lamp status (ON / OFF) |
|:---:|:---:|:---:|:---:|
| 1 |OFF |OFF | ON |
| 2 | OFF| ON | OFF|
| 3 |ON  | OFF| OFF|
| 4 | ON |ON  |ON  |

## B. CROSS CONNECTION

### Circuit diagram
<img width="825" height="431" alt="Screenshot 2026-12-06 111012" src="https://github.com/user-attachments/assets/f2e5f2be-1355-4e3e-8176-0a9eafae1898" />



### Tabulation 2: Truth table – cross connection

*Enter the switch position as UP / DOWN (or 1 / 0) and the lamp status as ON / OFF for each combination.*

| S. No. | Switch S1 position | Switch S2 position | Lamp status (ON / OFF) |
|:---:|:---:|:---:|:---:|
| 1 |OFF|OFF|OFF |
| 2 |ON |ON |ON  |
| 3 |ON |OFF|ON  |
| 4 |ON |ON |OFF |

## SIMULATION USING PROTEUS

Build both the direct and cross connection circuits in Proteus using an AC source, two SPDT switches and a lamp. Run the simulation for each switch combination and paste screenshots showing the lamp ON and OFF states.

### A. Direct connection – simulation

*[ Paste the Proteus direct connection simulation screenshot here ]*
<img width="818" height="465" alt="Screenshot 2026-12-06 110711" src="https://github.com/user-attachments/assets/11fd7f87-3419-48a6-ba0e-e4a6575fe234" />



**Figure 3:** Proteus simulation – direct connection

### B. Cross connection – simulation

*[ Paste the Proteus cross connection simulation screenshot here ]*

**Figure 4:** Proteus simulation – cross connection
<img width="1117" height="643" alt="Screenshot 2026-12-06 111942" src="https://github.com/user-attachments/assets/7aeb26b4-52fb-4453-ace8-0269ebbaa932" />

## RESULT

Thus, the staircase wiring was connected and tested for both direct and cross connections, and the lamp was controlled from two different places using two-way switches.
