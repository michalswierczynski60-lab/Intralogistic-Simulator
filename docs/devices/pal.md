# Pallets and robots

[← All devices](../devices.md)

- [Pallet roller conveyor](#pallet-roller-conveyor)
- [Pallet chain conveyor](#pallet-chain-conveyor)
- [Pallet conveyor for a stacker crane](#pallet-conveyor-for-a-stacker-crane)
- [Pallet transfer 90°](#pallet-transfer-90)
- [Pallet turntable](#pallet-turntable)
- [Pallet lift](#pallet-lift)
- [Pallet stand](#pallet-stand)
- [Pallet magazine](#pallet-magazine)
- [Layer palletizer](#layer-palletizer)
- [Pallet wrapper](#pallet-wrapper)
- [Pallet check: weight and contour](#pallet-check-weight-and-contour)

## Pallet roller conveyor

<img src="../img/proll.webp" width="420" alt="Pallet roller conveyor">

A conveyor with heavy rollers for pallets. Pallets travel along their bottom boards.

### What you can do

- Set the length, width, speed and height.
- Choose one of the drives below. The program assigns the matching signals and address size. A basic inverter has a few settings, an advanced one also has speed limits, an S-curve, a current limit, a brake and automatic fault reset.
- With a geared motor, choose the *Motor power*. The panel shows the recommended power for the load, the highest load for the chosen motor and the whole calculation.
- Set the *Permitted load* and see what your program does when the drive overheats, or stop the motor with *Block drive*.
- Stop the drive from your PLC program when an E-STOP or a safety device trips.

**Simulate fault:** The drive stops and reports a fault in its own way, for example by a bit, a state or a fault code.

### Signals

#### Signals of the drive

The default is *Basic inverter, terminal control (BOOL)*. Open another one to see its signals.

<details open>
<summary><b>Basic inverter, terminal control (BOOL)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_FWD_PCONV1000` | 0.0 | BOOL | Runs forward as long as the bit is 1 |
| `Q_REV_PCONV1000` | 0.1 | BOOL | Runs in reverse. Both directions at once mean stop. Only with *Reversing operation* |
| `Q_RST_PCONV1000` | 0.2 | BOOL | Edge resets the fault |
| `Q_FAST_PCONV1000` | 0.3 | BOOL | Selects the speed. 0 = slow speed, 1 = 100%. Only with *Control from the PLC*: start, FAST/SLOW |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_RDY_PCONV1000` | 0.0 | BOOL | Ready: powered and without a fault |
| `I_FLT_PCONV1000` | 0.2 | BOOL | Fault: the drive is switched off |

</details>

<details>
<summary><b>Basic inverter (start, speed, status)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_RUN_PCONV1000` | 0.0 | BOOL | Runs the drive forward as long as the bit is 1 |
| `Q_REV_PCONV1000` | 0.1 | BOOL | Runs in reverse. Both directions at once mean stop. Only with *Reversing operation* |
| `Q_RST_PCONV1000` | 0.2 | BOOL | Edge resets the fault |
| `Q_SPD_SP_PCONV1000` | 2–3 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_RDY_PCONV1000` | 0.0 | BOOL | Ready: powered and without a fault |
| `I_RUN_FB_PCONV1000` | 0.1 | BOOL | Running feedback. The drive is turning |
| `I_FLT_PCONV1000` | 0.2 | BOOL | Fault: the drive is switched off |
| `I_AT_SPD_PCONV1000` | 0.3 | BOOL | The set speed has been reached |
| `I_SPD_ACT_PCONV1000` | 2–3 | INT | Actual speed. 16384 = 100% |

</details>

<details>
<summary><b>Advanced inverter (start, speed, status)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_RUN_PCONV1000` | 0.0 | BOOL | Runs the drive forward as long as the bit is 1 |
| `Q_REV_PCONV1000` | 0.1 | BOOL | Runs in reverse. Both directions at once mean stop. Only with *Reversing operation* |
| `Q_RST_PCONV1000` | 0.2 | BOOL | Edge resets the fault |
| `Q_SPD_SP_PCONV1000` | 2–3 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_RDY_PCONV1000` | 0.0 | BOOL | Ready: powered and without a fault |
| `I_RUN_FB_PCONV1000` | 0.1 | BOOL | Running feedback. The drive is turning |
| `I_FLT_PCONV1000` | 0.2 | BOOL | Fault: the drive is switched off |
| `I_AT_SPD_PCONV1000` | 0.3 | BOOL | The set speed has been reached |
| `I_WARN_PCONV1000` | 0.4 | BOOL | 1 = the motor is overheating, but the drive still runs |
| `I_SPD_ACT_PCONV1000` | 2–3 | INT | Actual speed. 16384 = 100% |

</details>

<details>
<summary><b>Advanced inverter, drive profile bits (telegram 1)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_STW1_PCONV1000` | 0–1 | WORD | Control word: 16#047E, then 16#047F. Only with *Control bits in the PLC*: one word (WORD) |
| `Q_PLC_CTRL_PCONV1000` | 0.2 | BOOL | Bit 10. 1 = the drive follows the PLC. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_DIR_REV_PCONV1000` | 0.3 | BOOL | Bit 11. 1 = runs backwards. Only with *Reversing operation* |
| `Q_ON_PCONV1000` | 1.0 | BOOL | Bit 0. 1 = switches the drive on, 0 = brakes and switches it off. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_COAST_PCONV1000` | 1.1 | BOOL | Bit 1. 0 = cuts off the motor at once. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_QSTOP_PCONV1000` | 1.2 | BOOL | Bit 2. 0 = fastest braking. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_OP_EN_PCONV1000` | 1.3 | BOOL | Bit 3. 1 = the motor may turn. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RAMP_EN_PCONV1000` | 1.4 | BOOL | Bit 4. 0 = the speed drops to zero at once, without a ramp. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RAMP_RUN_PCONV1000` | 1.5 | BOOL | Bit 5. 0 = the speed stays as it is now. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_SP_EN_PCONV1000` | 1.6 | BOOL | Bit 6. 0 = the setpoint counts as zero and the drive slows down on the ramp. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RST_PCONV1000` | 1.7 | BOOL | Bit 7. A change from 0 to 1 resets the fault. Only with *Control bits in the PLC*: separate named signals |
| `Q_SPD_SP_PCONV1000` | 2–3 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_SPD_OK_PCONV1000` | 0.0 | BOOL | Bit 8. 1 = the speed is within 10% of the setpoint. Only with *Control bits in the PLC*: separate named signals |
| `I_ZSW1_PCONV1000` | 0–1 | WORD | Bit 3 fault, bit 7 warning. Only with *Control bits in the PLC*: one word (WORD) |
| `I_CTRL_REQ_PCONV1000` | 0.1 | BOOL | Bit 9. 1 = the drive expects control from the PLC. Only with *Control bits in the PLC*: separate named signals |
| `I_AT_SPD_PCONV1000` | 0.2 | BOOL | Bit 10. 1 = the set speed has been reached. Only with *Control bits in the PLC*: separate named signals |
| `I_CURR_OK_PCONV1000` | 0.3 | BOOL | Bit 11. 0 = the drive has reached its current limit. Only with *Control bits in the PLC*: separate named signals |
| `I_MTR_OK_PCONV1000` | 0.5 | BOOL | Bit 13. 0 = the motor is too hot. Only with *Control bits in the PLC*: separate named signals |
| `I_FWD_FB_PCONV1000` | 0.6 | BOOL | Bit 14. 1 = running forwards or stopped. Only with *Control bits in the PLC*: separate named signals |
| `I_INV_OK_PCONV1000` | 0.7 | BOOL | Bit 15. 1 = the inverter is not overloaded. Always 1 in the simulation. Only with *Control bits in the PLC*: separate named signals |
| `I_RDY_ON_PCONV1000` | 1.0 | BOOL | Bit 0. 1 = can be switched on: powered, no fault and not inhibited. Only with *Control bits in the PLC*: separate named signals |
| `I_ON_STS_PCONV1000` | 1.1 | BOOL | Bit 1. 1 = switched on by bit 0. Only with *Control bits in the PLC*: separate named signals |
| `I_RUN_FB_PCONV1000` | 1.2 | BOOL | Bit 2. 1 = the drive runs and follows the speed setpoint. Only with *Control bits in the PLC*: separate named signals |
| `I_FLT_PCONV1000` | 1.3 | BOOL | Bit 3. 1 = fault, the drive stands still. Control bit 7 resets it. Only with *Control bits in the PLC*: separate named signals |
| `I_NO_COAST_PCONV1000` | 1.4 | BOOL | Bit 4. 0 = the motor is cut off by control bit 1. Only with *Control bits in the PLC*: separate named signals |
| `I_NO_QSTOP_PCONV1000` | 1.5 | BOOL | Bit 5. 0 = the quick stop from control bit 2 is active. Only with *Control bits in the PLC*: separate named signals |
| `I_ON_INH_PCONV1000` | 1.6 | BOOL | Bit 6. 1 = cannot be switched on until control bit 0 returns to 0. Only with *Control bits in the PLC*: separate named signals |
| `I_WARN_PCONV1000` | 1.7 | BOOL | Bit 7. 1 = the motor is overheating, but the drive still runs. Only with *Control bits in the PLC*: separate named signals |
| `I_SPD_ACT_PCONV1000` | 2–3 | INT | Actual speed. 16384 = 100% |

</details>

<details>
<summary><b>Advanced inverter, profile bits and motor current</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_STW_PCONV1000` | 0–1 | WORD | Control word: 16#047E, then 16#047F. Only with *Control bits in the PLC*: one word (WORD) |
| `Q_PLC_CTRL_PCONV1000` | 0.2 | BOOL | Bit 10. 1 = the drive follows the PLC. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_DIR_REV_PCONV1000` | 0.4 | BOOL | Bit 12. 1 = runs backwards. Only with *Reversing operation* |
| `Q_ON_PCONV1000` | 1.0 | BOOL | Bit 0. 1 = switches the drive on, 0 = brakes and switches it off. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_COAST_PCONV1000` | 1.1 | BOOL | Bit 1. 0 = cuts off the motor at once. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_QSTOP_PCONV1000` | 1.2 | BOOL | Bit 2. 0 = fastest braking. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_OP_EN_PCONV1000` | 1.3 | BOOL | Bit 3. 1 = the motor may turn. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RAMP_EN_PCONV1000` | 1.4 | BOOL | Bit 4. 0 = the speed drops to zero at once, without a ramp. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RAMP_RUN_PCONV1000` | 1.5 | BOOL | Bit 5. 0 = the speed stays as it is now. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_SP_EN_PCONV1000` | 1.6 | BOOL | Bit 6. 0 = the setpoint counts as zero and the drive slows down on the ramp. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RST_PCONV1000` | 1.7 | BOOL | Bit 7. A change from 0 to 1 resets the fault. Only with *Control bits in the PLC*: separate named signals |
| `Q_SPD_SP_PCONV1000` | 2–3 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_AT_SPD_PCONV1000` | 0.0 | BOOL | Bit 8. 1 = the set speed has been reached. Only with *Control bits in the PLC*: separate named signals |
| `I_ZSW_PCONV1000` | 0–1 | WORD | Bit 3 fault, bit 7 warning, bit 8 speed reached. Only with *Control bits in the PLC*: one word (WORD) |
| `I_CTRL_REQ_PCONV1000` | 0.1 | BOOL | Bit 9. 1 = the drive expects control from the PLC. Only with *Control bits in the PLC*: separate named signals |
| `I_FWD_FB_PCONV1000` | 0.3 | BOOL | Bit 11. 1 = running forwards. Only with *Control bits in the PLC*: separate named signals |
| `I_REV_FB_PCONV1000` | 0.4 | BOOL | Bit 12. 1 = running backwards. Only with *Control bits in the PLC*: separate named signals |
| `I_RDY_ON_PCONV1000` | 1.0 | BOOL | Bit 0. 1 = can be switched on: powered, no fault and not inhibited. Only with *Control bits in the PLC*: separate named signals |
| `I_ON_STS_PCONV1000` | 1.1 | BOOL | Bit 1. 1 = switched on by bit 0. Only with *Control bits in the PLC*: separate named signals |
| `I_RUN_FB_PCONV1000` | 1.2 | BOOL | Bit 2. 1 = the drive runs and follows the speed setpoint. Only with *Control bits in the PLC*: separate named signals |
| `I_FLT_PCONV1000` | 1.3 | BOOL | Bit 3. 1 = fault, the drive stands still. Control bit 7 resets it. Only with *Control bits in the PLC*: separate named signals |
| `I_NO_COAST_PCONV1000` | 1.4 | BOOL | Bit 4. 0 = the motor is cut off by control bit 1. Only with *Control bits in the PLC*: separate named signals |
| `I_NO_QSTOP_PCONV1000` | 1.5 | BOOL | Bit 5. 0 = the quick stop from control bit 2 is active. Only with *Control bits in the PLC*: separate named signals |
| `I_ON_INH_PCONV1000` | 1.6 | BOOL | Bit 6. 1 = cannot be switched on until control bit 0 returns to 0. Only with *Control bits in the PLC*: separate named signals |
| `I_WARN_PCONV1000` | 1.7 | BOOL | Bit 7. 1 = the motor is overheating, but the drive still runs. Only with *Control bits in the PLC*: separate named signals |
| `I_SPD_ACT_PCONV1000` | 2–3 | INT | Actual speed. 16384 = 100% |
| `I_CURR_ACT_PCONV1000` | 4–5 | INT | Motor current [0,1% In] |

</details>

<details>
<summary><b>Advanced inverter, simple bits and ramp from the PLC</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_PO1_PCONV1000` | 0–1 | WORD | Control: 16#0006 = run, 16#0040 = reset. Only with *Control bits in the PLC*: one word (WORD) |
| `Q_INHIBIT_PCONV1000` | 1.0 | BOOL | Bit 0. 1 = the drive is inhibited. Set 0 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_QSTOP_PCONV1000` | 1.1 | BOOL | Bit 1. 0 = fastest braking. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RUN_PCONV1000` | 1.2 | BOOL | Bit 2. 1 = runs at the set speed, 0 = brakes on the ramp. Only with *Control bits in the PLC*: separate named signals |
| `Q_RST_PCONV1000` | 1.6 | BOOL | Bit 6. A change from 0 to 1 resets the fault. Only with *Control bits in the PLC*: separate named signals |
| `Q_SPD_SP_PCONV1000` | 2–3 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |
| `Q_RAMP_T_PCONV1000` | 4–5 | INT | Ramp [ms], 0 = from the parameter |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_STATE_PCONV1000` | 0 | BYTE | 2 stopped, 4 running; with a fault 84 overload, 8 motor blocked. Only with *Control bits in the PLC*: separate named signals |
| `I_PI1_PCONV1000` | 0–1 | WORD | Bit 5 fault, bits 8–15 state or fault code. Only with *Control bits in the PLC*: one word (WORD) |
| `I_RUN_FB_PCONV1000` | 1.0 | BOOL | Bit 0. 1 = the drive runs and follows the speed setpoint. Only with *Control bits in the PLC*: separate named signals |
| `I_RDY_PCONV1000` | 1.1 | BOOL | Bit 1. 1 = powered and without a fault. Only with *Control bits in the PLC*: separate named signals |
| `I_PD_OK_PCONV1000` | 1.2 | BOOL | Bit 2. 1 = the drive accepts data from the PLC. Only with *Control bits in the PLC*: separate named signals |
| `I_FLT_PCONV1000` | 1.5 | BOOL | Bit 5. 1 = fault, the drive stands still. Control bit 6 resets it. Only with *Control bits in the PLC*: separate named signals |
| `I_CURR_ACT_PCONV1000` | 2–3 | INT | Motor current [0,1% In] |
| `I_PI3_PCONV1000` | 4–5 | WORD | Reserved, always 0. Only with *Control bits in the PLC*: one word (WORD) |

</details>

<details>
<summary><b>Soft starter (BOOL, also AS-i)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_FWD_PCONV1000` | 0.0 | BOOL | Runs forward as long as the bit is 1 |
| `Q_REV_PCONV1000` | 0.1 | BOOL | Runs in reverse. Both directions at once mean stop. Only with *Reversing operation* |
| `Q_RST_PCONV1000` | 0.2 | BOOL | Edge resets the fault |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_STATE_0_PCONV1000` | 0.0 | BOOL | State_1/State_0: 00 fault, 01 ready |
| `I_STATE_1_PCONV1000` | 0.1 | BOOL | 10 running with warning, 11 running |

</details>

<details>
<summary><b>Contactor / direct on line (BOOL)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_RUN_PCONV1000` | 0.0 | BOOL | Runs the drive forward as long as the bit is 1 |
| `Q_REV_PCONV1000` | 0.1 | BOOL | Runs in reverse. Both directions at once mean stop. Only with *Reversing operation* |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_MS_OK_PCONV1000` | 0.0 | BOOL | Drops to 0 after an overload. Motor circuit breaker on |

</details>

<details>
<summary><b>All settings (27)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Length | 3 m | 0.8–20 m |
| Width | 0.9 m | 0.5–2.5 m |
| Transport height | 0.5 m | 0.2–2 m |
| Speed 100% | 0.2 m/s | 0.05–3 m/s |
| Drive: Ramp 0–100% | 0.4 s | 0–10 s |
| Drive | Basic inverter, terminal control (BOOL) | Basic inverter (start, speed, status); Basic inverter, terminal control (BOOL); Advanced inverter (start, speed, status); Advanced inverter, drive profile bits (telegram 1); Advanced inverter, profile bits and motor current; Advanced inverter, simple bits and ramp from the PLC; Soft starter (BOOL, also AS-i); Contactor / direct on line (BOOL); Always on (no I/O) |
| Drive: Control bits in the PLC | separate named signals | separate named signals; one word (WORD) |
| Drive: Control from the PLC | start and direction, always 100% | start and direction, always 100%; start, direction, FAST/SLOW; speed in percent (SINT) |
| Drive: Control from the PLC | start, always 100% | start, always 100%; start, FAST/SLOW |
| Drive: Motor power | match to the load | match to the load; 0,12 kW; 0,18 kW; 0,25 kW; 0,37 kW; 0,55 kW; 0,75 kW; 1,1 kW; 1,5 kW; 2,2 kW; 3 kW; 4 kW |
| Drive: Permitted load (0 = no check) | 1500 kg | 0–5000 kg |
| Drive: Deceleration ramp (0 = same as start) | 0 s | 0–10 s |
| Drive: FAST speed | 100 % | 5–100 % |
| Drive: SLOW speed | 50 % | 5–100 % |
| Drive: Ramp smoothing (S-curve) | 0 % | 0–100 % |
| Drive: Minimum speed | 0 % | 0–100 % |
| Drive: Maximum speed | 100 % | 5–100 % |
| Drive: When start is removed | on the ramp | on the ramp; coasting |
| Drive: Brake release time | 0 s | 0–2 s |
| Drive: Rated motor current (0 = from the power) | 0 A | 0–30 A |
| Drive: Current limit | 150 % | 50–200 % |
| Drive: Trip time when blocked | 1 s | 0.1–10 s |
| Drive: Automatic fault reset, attempts | 0 | 0–5 |
| Drive: Reversing operation | off | on, off |
| Drive: Safety zone (STO) | – |  |
| Support legs | on | on, off |
| Leg bracing | Automatic, by height | Automatic, by height; None; H frame; Truss |

</details>

↑ Top · [All devices](../devices.md)

## Pallet chain conveyor

<img src="../img/pchain.webp" width="420" alt="Pallet chain conveyor">

A conveyor with three chains for pallets. Pallets travel across their bottom boards.

### What you can do

- Connect it to the side of a pallet transfer.
- Choose one of the drives below. The program assigns the matching signals and address size. A basic inverter has a few settings, an advanced one also has speed limits, an S-curve, a current limit, a brake and automatic fault reset.
- With a geared motor, choose the *Motor power*. The panel shows the recommended power for the load, the highest load for the chosen motor and the whole calculation.
- Set the *Permitted load* and see what your program does when the drive overheats, or stop the motor with *Block drive*.
- Stop the drive from your PLC program when an E-STOP or a safety device trips.

**Simulate fault:** The drive stops and reports a fault in its own way, for example by a bit, a state or a fault code.

### Signals

#### Signals of the drive

The default is *Basic inverter, terminal control (BOOL)*. Open another one to see its signals.

<details open>
<summary><b>Basic inverter, terminal control (BOOL)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_FWD_PCHN1000` | 0.0 | BOOL | Runs forward as long as the bit is 1 |
| `Q_REV_PCHN1000` | 0.1 | BOOL | Runs in reverse. Both directions at once mean stop. Only with *Reversing operation* |
| `Q_RST_PCHN1000` | 0.2 | BOOL | Edge resets the fault |
| `Q_FAST_PCHN1000` | 0.3 | BOOL | Selects the speed. 0 = slow speed, 1 = 100%. Only with *Control from the PLC*: start, FAST/SLOW |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_RDY_PCHN1000` | 0.0 | BOOL | Ready: powered and without a fault |
| `I_FLT_PCHN1000` | 0.2 | BOOL | Fault: the drive is switched off |

</details>

<details>
<summary><b>Basic inverter (start, speed, status)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_RUN_PCHN1000` | 0.0 | BOOL | Runs the drive forward as long as the bit is 1 |
| `Q_REV_PCHN1000` | 0.1 | BOOL | Runs in reverse. Both directions at once mean stop. Only with *Reversing operation* |
| `Q_RST_PCHN1000` | 0.2 | BOOL | Edge resets the fault |
| `Q_SPD_SP_PCHN1000` | 2–3 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_RDY_PCHN1000` | 0.0 | BOOL | Ready: powered and without a fault |
| `I_RUN_FB_PCHN1000` | 0.1 | BOOL | Running feedback. The drive is turning |
| `I_FLT_PCHN1000` | 0.2 | BOOL | Fault: the drive is switched off |
| `I_AT_SPD_PCHN1000` | 0.3 | BOOL | The set speed has been reached |
| `I_SPD_ACT_PCHN1000` | 2–3 | INT | Actual speed. 16384 = 100% |

</details>

<details>
<summary><b>Advanced inverter (start, speed, status)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_RUN_PCHN1000` | 0.0 | BOOL | Runs the drive forward as long as the bit is 1 |
| `Q_REV_PCHN1000` | 0.1 | BOOL | Runs in reverse. Both directions at once mean stop. Only with *Reversing operation* |
| `Q_RST_PCHN1000` | 0.2 | BOOL | Edge resets the fault |
| `Q_SPD_SP_PCHN1000` | 2–3 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_RDY_PCHN1000` | 0.0 | BOOL | Ready: powered and without a fault |
| `I_RUN_FB_PCHN1000` | 0.1 | BOOL | Running feedback. The drive is turning |
| `I_FLT_PCHN1000` | 0.2 | BOOL | Fault: the drive is switched off |
| `I_AT_SPD_PCHN1000` | 0.3 | BOOL | The set speed has been reached |
| `I_WARN_PCHN1000` | 0.4 | BOOL | 1 = the motor is overheating, but the drive still runs |
| `I_SPD_ACT_PCHN1000` | 2–3 | INT | Actual speed. 16384 = 100% |

</details>

<details>
<summary><b>Advanced inverter, drive profile bits (telegram 1)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_STW1_PCHN1000` | 0–1 | WORD | Control word: 16#047E, then 16#047F. Only with *Control bits in the PLC*: one word (WORD) |
| `Q_PLC_CTRL_PCHN1000` | 0.2 | BOOL | Bit 10. 1 = the drive follows the PLC. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_DIR_REV_PCHN1000` | 0.3 | BOOL | Bit 11. 1 = runs backwards. Only with *Reversing operation* |
| `Q_ON_PCHN1000` | 1.0 | BOOL | Bit 0. 1 = switches the drive on, 0 = brakes and switches it off. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_COAST_PCHN1000` | 1.1 | BOOL | Bit 1. 0 = cuts off the motor at once. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_QSTOP_PCHN1000` | 1.2 | BOOL | Bit 2. 0 = fastest braking. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_OP_EN_PCHN1000` | 1.3 | BOOL | Bit 3. 1 = the motor may turn. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RAMP_EN_PCHN1000` | 1.4 | BOOL | Bit 4. 0 = the speed drops to zero at once, without a ramp. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RAMP_RUN_PCHN1000` | 1.5 | BOOL | Bit 5. 0 = the speed stays as it is now. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_SP_EN_PCHN1000` | 1.6 | BOOL | Bit 6. 0 = the setpoint counts as zero and the drive slows down on the ramp. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RST_PCHN1000` | 1.7 | BOOL | Bit 7. A change from 0 to 1 resets the fault. Only with *Control bits in the PLC*: separate named signals |
| `Q_SPD_SP_PCHN1000` | 2–3 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_SPD_OK_PCHN1000` | 0.0 | BOOL | Bit 8. 1 = the speed is within 10% of the setpoint. Only with *Control bits in the PLC*: separate named signals |
| `I_ZSW1_PCHN1000` | 0–1 | WORD | Bit 3 fault, bit 7 warning. Only with *Control bits in the PLC*: one word (WORD) |
| `I_CTRL_REQ_PCHN1000` | 0.1 | BOOL | Bit 9. 1 = the drive expects control from the PLC. Only with *Control bits in the PLC*: separate named signals |
| `I_AT_SPD_PCHN1000` | 0.2 | BOOL | Bit 10. 1 = the set speed has been reached. Only with *Control bits in the PLC*: separate named signals |
| `I_CURR_OK_PCHN1000` | 0.3 | BOOL | Bit 11. 0 = the drive has reached its current limit. Only with *Control bits in the PLC*: separate named signals |
| `I_MTR_OK_PCHN1000` | 0.5 | BOOL | Bit 13. 0 = the motor is too hot. Only with *Control bits in the PLC*: separate named signals |
| `I_FWD_FB_PCHN1000` | 0.6 | BOOL | Bit 14. 1 = running forwards or stopped. Only with *Control bits in the PLC*: separate named signals |
| `I_INV_OK_PCHN1000` | 0.7 | BOOL | Bit 15. 1 = the inverter is not overloaded. Always 1 in the simulation. Only with *Control bits in the PLC*: separate named signals |
| `I_RDY_ON_PCHN1000` | 1.0 | BOOL | Bit 0. 1 = can be switched on: powered, no fault and not inhibited. Only with *Control bits in the PLC*: separate named signals |
| `I_ON_STS_PCHN1000` | 1.1 | BOOL | Bit 1. 1 = switched on by bit 0. Only with *Control bits in the PLC*: separate named signals |
| `I_RUN_FB_PCHN1000` | 1.2 | BOOL | Bit 2. 1 = the drive runs and follows the speed setpoint. Only with *Control bits in the PLC*: separate named signals |
| `I_FLT_PCHN1000` | 1.3 | BOOL | Bit 3. 1 = fault, the drive stands still. Control bit 7 resets it. Only with *Control bits in the PLC*: separate named signals |
| `I_NO_COAST_PCHN1000` | 1.4 | BOOL | Bit 4. 0 = the motor is cut off by control bit 1. Only with *Control bits in the PLC*: separate named signals |
| `I_NO_QSTOP_PCHN1000` | 1.5 | BOOL | Bit 5. 0 = the quick stop from control bit 2 is active. Only with *Control bits in the PLC*: separate named signals |
| `I_ON_INH_PCHN1000` | 1.6 | BOOL | Bit 6. 1 = cannot be switched on until control bit 0 returns to 0. Only with *Control bits in the PLC*: separate named signals |
| `I_WARN_PCHN1000` | 1.7 | BOOL | Bit 7. 1 = the motor is overheating, but the drive still runs. Only with *Control bits in the PLC*: separate named signals |
| `I_SPD_ACT_PCHN1000` | 2–3 | INT | Actual speed. 16384 = 100% |

</details>

<details>
<summary><b>Advanced inverter, profile bits and motor current</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_STW_PCHN1000` | 0–1 | WORD | Control word: 16#047E, then 16#047F. Only with *Control bits in the PLC*: one word (WORD) |
| `Q_PLC_CTRL_PCHN1000` | 0.2 | BOOL | Bit 10. 1 = the drive follows the PLC. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_DIR_REV_PCHN1000` | 0.4 | BOOL | Bit 12. 1 = runs backwards. Only with *Reversing operation* |
| `Q_ON_PCHN1000` | 1.0 | BOOL | Bit 0. 1 = switches the drive on, 0 = brakes and switches it off. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_COAST_PCHN1000` | 1.1 | BOOL | Bit 1. 0 = cuts off the motor at once. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_QSTOP_PCHN1000` | 1.2 | BOOL | Bit 2. 0 = fastest braking. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_OP_EN_PCHN1000` | 1.3 | BOOL | Bit 3. 1 = the motor may turn. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RAMP_EN_PCHN1000` | 1.4 | BOOL | Bit 4. 0 = the speed drops to zero at once, without a ramp. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RAMP_RUN_PCHN1000` | 1.5 | BOOL | Bit 5. 0 = the speed stays as it is now. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_SP_EN_PCHN1000` | 1.6 | BOOL | Bit 6. 0 = the setpoint counts as zero and the drive slows down on the ramp. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RST_PCHN1000` | 1.7 | BOOL | Bit 7. A change from 0 to 1 resets the fault. Only with *Control bits in the PLC*: separate named signals |
| `Q_SPD_SP_PCHN1000` | 2–3 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_AT_SPD_PCHN1000` | 0.0 | BOOL | Bit 8. 1 = the set speed has been reached. Only with *Control bits in the PLC*: separate named signals |
| `I_ZSW_PCHN1000` | 0–1 | WORD | Bit 3 fault, bit 7 warning, bit 8 speed reached. Only with *Control bits in the PLC*: one word (WORD) |
| `I_CTRL_REQ_PCHN1000` | 0.1 | BOOL | Bit 9. 1 = the drive expects control from the PLC. Only with *Control bits in the PLC*: separate named signals |
| `I_FWD_FB_PCHN1000` | 0.3 | BOOL | Bit 11. 1 = running forwards. Only with *Control bits in the PLC*: separate named signals |
| `I_REV_FB_PCHN1000` | 0.4 | BOOL | Bit 12. 1 = running backwards. Only with *Control bits in the PLC*: separate named signals |
| `I_RDY_ON_PCHN1000` | 1.0 | BOOL | Bit 0. 1 = can be switched on: powered, no fault and not inhibited. Only with *Control bits in the PLC*: separate named signals |
| `I_ON_STS_PCHN1000` | 1.1 | BOOL | Bit 1. 1 = switched on by bit 0. Only with *Control bits in the PLC*: separate named signals |
| `I_RUN_FB_PCHN1000` | 1.2 | BOOL | Bit 2. 1 = the drive runs and follows the speed setpoint. Only with *Control bits in the PLC*: separate named signals |
| `I_FLT_PCHN1000` | 1.3 | BOOL | Bit 3. 1 = fault, the drive stands still. Control bit 7 resets it. Only with *Control bits in the PLC*: separate named signals |
| `I_NO_COAST_PCHN1000` | 1.4 | BOOL | Bit 4. 0 = the motor is cut off by control bit 1. Only with *Control bits in the PLC*: separate named signals |
| `I_NO_QSTOP_PCHN1000` | 1.5 | BOOL | Bit 5. 0 = the quick stop from control bit 2 is active. Only with *Control bits in the PLC*: separate named signals |
| `I_ON_INH_PCHN1000` | 1.6 | BOOL | Bit 6. 1 = cannot be switched on until control bit 0 returns to 0. Only with *Control bits in the PLC*: separate named signals |
| `I_WARN_PCHN1000` | 1.7 | BOOL | Bit 7. 1 = the motor is overheating, but the drive still runs. Only with *Control bits in the PLC*: separate named signals |
| `I_SPD_ACT_PCHN1000` | 2–3 | INT | Actual speed. 16384 = 100% |
| `I_CURR_ACT_PCHN1000` | 4–5 | INT | Motor current [0,1% In] |

</details>

<details>
<summary><b>Advanced inverter, simple bits and ramp from the PLC</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_PO1_PCHN1000` | 0–1 | WORD | Control: 16#0006 = run, 16#0040 = reset. Only with *Control bits in the PLC*: one word (WORD) |
| `Q_INHIBIT_PCHN1000` | 1.0 | BOOL | Bit 0. 1 = the drive is inhibited. Set 0 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_QSTOP_PCHN1000` | 1.1 | BOOL | Bit 1. 0 = fastest braking. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RUN_PCHN1000` | 1.2 | BOOL | Bit 2. 1 = runs at the set speed, 0 = brakes on the ramp. Only with *Control bits in the PLC*: separate named signals |
| `Q_RST_PCHN1000` | 1.6 | BOOL | Bit 6. A change from 0 to 1 resets the fault. Only with *Control bits in the PLC*: separate named signals |
| `Q_SPD_SP_PCHN1000` | 2–3 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |
| `Q_RAMP_T_PCHN1000` | 4–5 | INT | Ramp [ms], 0 = from the parameter |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_STATE_PCHN1000` | 0 | BYTE | 2 stopped, 4 running; with a fault 84 overload, 8 motor blocked. Only with *Control bits in the PLC*: separate named signals |
| `I_PI1_PCHN1000` | 0–1 | WORD | Bit 5 fault, bits 8–15 state or fault code. Only with *Control bits in the PLC*: one word (WORD) |
| `I_RUN_FB_PCHN1000` | 1.0 | BOOL | Bit 0. 1 = the drive runs and follows the speed setpoint. Only with *Control bits in the PLC*: separate named signals |
| `I_RDY_PCHN1000` | 1.1 | BOOL | Bit 1. 1 = powered and without a fault. Only with *Control bits in the PLC*: separate named signals |
| `I_PD_OK_PCHN1000` | 1.2 | BOOL | Bit 2. 1 = the drive accepts data from the PLC. Only with *Control bits in the PLC*: separate named signals |
| `I_FLT_PCHN1000` | 1.5 | BOOL | Bit 5. 1 = fault, the drive stands still. Control bit 6 resets it. Only with *Control bits in the PLC*: separate named signals |
| `I_CURR_ACT_PCHN1000` | 2–3 | INT | Motor current [0,1% In] |
| `I_PI3_PCHN1000` | 4–5 | WORD | Reserved, always 0. Only with *Control bits in the PLC*: one word (WORD) |

</details>

<details>
<summary><b>Soft starter (BOOL, also AS-i)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_FWD_PCHN1000` | 0.0 | BOOL | Runs forward as long as the bit is 1 |
| `Q_REV_PCHN1000` | 0.1 | BOOL | Runs in reverse. Both directions at once mean stop. Only with *Reversing operation* |
| `Q_RST_PCHN1000` | 0.2 | BOOL | Edge resets the fault |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_STATE_0_PCHN1000` | 0.0 | BOOL | State_1/State_0: 00 fault, 01 ready |
| `I_STATE_1_PCHN1000` | 0.1 | BOOL | 10 running with warning, 11 running |

</details>

<details>
<summary><b>Contactor / direct on line (BOOL)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_RUN_PCHN1000` | 0.0 | BOOL | Runs the drive forward as long as the bit is 1 |
| `Q_REV_PCHN1000` | 0.1 | BOOL | Runs in reverse. Both directions at once mean stop. Only with *Reversing operation* |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_MS_OK_PCHN1000` | 0.0 | BOOL | Drops to 0 after an overload. Motor circuit breaker on |

</details>

<details>
<summary><b>All settings (27)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Length | 3 m | 0.8–20 m |
| Width | 1.3 m | 0.5–2.5 m |
| Transport height | 0.5 m | 0.2–2 m |
| Speed 100% | 0.2 m/s | 0.05–3 m/s |
| Drive: Ramp 0–100% | 0.4 s | 0–10 s |
| Drive | Basic inverter, terminal control (BOOL) | Basic inverter (start, speed, status); Basic inverter, terminal control (BOOL); Advanced inverter (start, speed, status); Advanced inverter, drive profile bits (telegram 1); Advanced inverter, profile bits and motor current; Advanced inverter, simple bits and ramp from the PLC; Soft starter (BOOL, also AS-i); Contactor / direct on line (BOOL); Always on (no I/O) |
| Drive: Control bits in the PLC | separate named signals | separate named signals; one word (WORD) |
| Drive: Control from the PLC | start and direction, always 100% | start and direction, always 100%; start, direction, FAST/SLOW; speed in percent (SINT) |
| Drive: Control from the PLC | start, always 100% | start, always 100%; start, FAST/SLOW |
| Drive: Motor power | match to the load | match to the load; 0,12 kW; 0,18 kW; 0,25 kW; 0,37 kW; 0,55 kW; 0,75 kW; 1,1 kW; 1,5 kW; 2,2 kW; 3 kW; 4 kW |
| Drive: Permitted load (0 = no check) | 1500 kg | 0–5000 kg |
| Drive: Deceleration ramp (0 = same as start) | 0 s | 0–10 s |
| Drive: FAST speed | 100 % | 5–100 % |
| Drive: SLOW speed | 50 % | 5–100 % |
| Drive: Ramp smoothing (S-curve) | 0 % | 0–100 % |
| Drive: Minimum speed | 0 % | 0–100 % |
| Drive: Maximum speed | 100 % | 5–100 % |
| Drive: When start is removed | on the ramp | on the ramp; coasting |
| Drive: Brake release time | 0 s | 0–2 s |
| Drive: Rated motor current (0 = from the power) | 0 A | 0–30 A |
| Drive: Current limit | 150 % | 50–200 % |
| Drive: Trip time when blocked | 1 s | 0.1–10 s |
| Drive: Automatic fault reset, attempts | 0 | 0–5 |
| Drive: Reversing operation | off | on, off |
| Drive: Safety zone (STO) | – |  |
| Support legs | on | on, off |
| Leg bracing | Automatic, by height | Automatic, by height; None; H frame; Truss |

</details>

↑ Top · [All devices](../devices.md)

## Pallet conveyor for a stacker crane

<img src="../img/pfork.webp" width="420" alt="Pallet conveyor for a stacker crane">

A conveyor on which a stacker crane picks up and puts down pallets. The space between its three chains is left for the fork.

### What you can do

- Place it at the crane station on either side of the aisle and connect the other end to another pallet conveyor.
- Choose the pallet type and the end where the crane stands. The drive moves to the other side.
- Add your own sensors as on other conveyors. A pallet ready for pickup stands with its front flush with the end at the crane.
- Choose one of the drives below. The program assigns the matching signals and address size. A basic inverter has a few settings, an advanced one also has speed limits, an S-curve, a current limit, a brake and automatic fault reset.
- With a geared motor, choose the *Motor power*. The panel shows the recommended power for the load, the highest load for the chosen motor and the whole calculation.
- Set the *Permitted load* and see what your program does when the drive overheats, or stop the motor with *Block drive*.
- Stop the drive from your PLC program when an E-STOP or a safety device trips.

**Simulate fault:** The drive stops and reports a fault in its own way, for example by a bit, a state or a fault code.

### Signals

#### Signals of the drive

The default is *Basic inverter, terminal control (BOOL)*. Open another one to see its signals.

<details open>
<summary><b>Basic inverter, terminal control (BOOL)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_FWD_PFRK1000` | 0.0 | BOOL | Runs forward as long as the bit is 1 |
| `Q_REV_PFRK1000` | 0.1 | BOOL | Runs in reverse. Both directions at once mean stop. Only with *Reversing operation* |
| `Q_RST_PFRK1000` | 0.2 | BOOL | Edge resets the fault |
| `Q_FAST_PFRK1000` | 0.3 | BOOL | Selects the speed. 0 = slow speed, 1 = 100%. Only with *Control from the PLC*: start, FAST/SLOW |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_RDY_PFRK1000` | 0.0 | BOOL | Ready: powered and without a fault |
| `I_FLT_PFRK1000` | 0.2 | BOOL | Fault: the drive is switched off |

</details>

<details>
<summary><b>Basic inverter (start, speed, status)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_RUN_PFRK1000` | 0.0 | BOOL | Runs the drive forward as long as the bit is 1 |
| `Q_REV_PFRK1000` | 0.1 | BOOL | Runs in reverse. Both directions at once mean stop. Only with *Reversing operation* |
| `Q_RST_PFRK1000` | 0.2 | BOOL | Edge resets the fault |
| `Q_SPD_SP_PFRK1000` | 2–3 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_RDY_PFRK1000` | 0.0 | BOOL | Ready: powered and without a fault |
| `I_RUN_FB_PFRK1000` | 0.1 | BOOL | Running feedback. The drive is turning |
| `I_FLT_PFRK1000` | 0.2 | BOOL | Fault: the drive is switched off |
| `I_AT_SPD_PFRK1000` | 0.3 | BOOL | The set speed has been reached |
| `I_SPD_ACT_PFRK1000` | 2–3 | INT | Actual speed. 16384 = 100% |

</details>

<details>
<summary><b>Advanced inverter (start, speed, status)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_RUN_PFRK1000` | 0.0 | BOOL | Runs the drive forward as long as the bit is 1 |
| `Q_REV_PFRK1000` | 0.1 | BOOL | Runs in reverse. Both directions at once mean stop. Only with *Reversing operation* |
| `Q_RST_PFRK1000` | 0.2 | BOOL | Edge resets the fault |
| `Q_SPD_SP_PFRK1000` | 2–3 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_RDY_PFRK1000` | 0.0 | BOOL | Ready: powered and without a fault |
| `I_RUN_FB_PFRK1000` | 0.1 | BOOL | Running feedback. The drive is turning |
| `I_FLT_PFRK1000` | 0.2 | BOOL | Fault: the drive is switched off |
| `I_AT_SPD_PFRK1000` | 0.3 | BOOL | The set speed has been reached |
| `I_WARN_PFRK1000` | 0.4 | BOOL | 1 = the motor is overheating, but the drive still runs |
| `I_SPD_ACT_PFRK1000` | 2–3 | INT | Actual speed. 16384 = 100% |

</details>

<details>
<summary><b>Advanced inverter, drive profile bits (telegram 1)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_STW1_PFRK1000` | 0–1 | WORD | Control word: 16#047E, then 16#047F. Only with *Control bits in the PLC*: one word (WORD) |
| `Q_PLC_CTRL_PFRK1000` | 0.2 | BOOL | Bit 10. 1 = the drive follows the PLC. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_DIR_REV_PFRK1000` | 0.3 | BOOL | Bit 11. 1 = runs backwards. Only with *Reversing operation* |
| `Q_ON_PFRK1000` | 1.0 | BOOL | Bit 0. 1 = switches the drive on, 0 = brakes and switches it off. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_COAST_PFRK1000` | 1.1 | BOOL | Bit 1. 0 = cuts off the motor at once. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_QSTOP_PFRK1000` | 1.2 | BOOL | Bit 2. 0 = fastest braking. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_OP_EN_PFRK1000` | 1.3 | BOOL | Bit 3. 1 = the motor may turn. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RAMP_EN_PFRK1000` | 1.4 | BOOL | Bit 4. 0 = the speed drops to zero at once, without a ramp. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RAMP_RUN_PFRK1000` | 1.5 | BOOL | Bit 5. 0 = the speed stays as it is now. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_SP_EN_PFRK1000` | 1.6 | BOOL | Bit 6. 0 = the setpoint counts as zero and the drive slows down on the ramp. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RST_PFRK1000` | 1.7 | BOOL | Bit 7. A change from 0 to 1 resets the fault. Only with *Control bits in the PLC*: separate named signals |
| `Q_SPD_SP_PFRK1000` | 2–3 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_SPD_OK_PFRK1000` | 0.0 | BOOL | Bit 8. 1 = the speed is within 10% of the setpoint. Only with *Control bits in the PLC*: separate named signals |
| `I_ZSW1_PFRK1000` | 0–1 | WORD | Bit 3 fault, bit 7 warning. Only with *Control bits in the PLC*: one word (WORD) |
| `I_CTRL_REQ_PFRK1000` | 0.1 | BOOL | Bit 9. 1 = the drive expects control from the PLC. Only with *Control bits in the PLC*: separate named signals |
| `I_AT_SPD_PFRK1000` | 0.2 | BOOL | Bit 10. 1 = the set speed has been reached. Only with *Control bits in the PLC*: separate named signals |
| `I_CURR_OK_PFRK1000` | 0.3 | BOOL | Bit 11. 0 = the drive has reached its current limit. Only with *Control bits in the PLC*: separate named signals |
| `I_MTR_OK_PFRK1000` | 0.5 | BOOL | Bit 13. 0 = the motor is too hot. Only with *Control bits in the PLC*: separate named signals |
| `I_FWD_FB_PFRK1000` | 0.6 | BOOL | Bit 14. 1 = running forwards or stopped. Only with *Control bits in the PLC*: separate named signals |
| `I_INV_OK_PFRK1000` | 0.7 | BOOL | Bit 15. 1 = the inverter is not overloaded. Always 1 in the simulation. Only with *Control bits in the PLC*: separate named signals |
| `I_RDY_ON_PFRK1000` | 1.0 | BOOL | Bit 0. 1 = can be switched on: powered, no fault and not inhibited. Only with *Control bits in the PLC*: separate named signals |
| `I_ON_STS_PFRK1000` | 1.1 | BOOL | Bit 1. 1 = switched on by bit 0. Only with *Control bits in the PLC*: separate named signals |
| `I_RUN_FB_PFRK1000` | 1.2 | BOOL | Bit 2. 1 = the drive runs and follows the speed setpoint. Only with *Control bits in the PLC*: separate named signals |
| `I_FLT_PFRK1000` | 1.3 | BOOL | Bit 3. 1 = fault, the drive stands still. Control bit 7 resets it. Only with *Control bits in the PLC*: separate named signals |
| `I_NO_COAST_PFRK1000` | 1.4 | BOOL | Bit 4. 0 = the motor is cut off by control bit 1. Only with *Control bits in the PLC*: separate named signals |
| `I_NO_QSTOP_PFRK1000` | 1.5 | BOOL | Bit 5. 0 = the quick stop from control bit 2 is active. Only with *Control bits in the PLC*: separate named signals |
| `I_ON_INH_PFRK1000` | 1.6 | BOOL | Bit 6. 1 = cannot be switched on until control bit 0 returns to 0. Only with *Control bits in the PLC*: separate named signals |
| `I_WARN_PFRK1000` | 1.7 | BOOL | Bit 7. 1 = the motor is overheating, but the drive still runs. Only with *Control bits in the PLC*: separate named signals |
| `I_SPD_ACT_PFRK1000` | 2–3 | INT | Actual speed. 16384 = 100% |

</details>

<details>
<summary><b>Advanced inverter, profile bits and motor current</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_STW_PFRK1000` | 0–1 | WORD | Control word: 16#047E, then 16#047F. Only with *Control bits in the PLC*: one word (WORD) |
| `Q_PLC_CTRL_PFRK1000` | 0.2 | BOOL | Bit 10. 1 = the drive follows the PLC. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_DIR_REV_PFRK1000` | 0.4 | BOOL | Bit 12. 1 = runs backwards. Only with *Reversing operation* |
| `Q_ON_PFRK1000` | 1.0 | BOOL | Bit 0. 1 = switches the drive on, 0 = brakes and switches it off. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_COAST_PFRK1000` | 1.1 | BOOL | Bit 1. 0 = cuts off the motor at once. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_QSTOP_PFRK1000` | 1.2 | BOOL | Bit 2. 0 = fastest braking. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_OP_EN_PFRK1000` | 1.3 | BOOL | Bit 3. 1 = the motor may turn. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RAMP_EN_PFRK1000` | 1.4 | BOOL | Bit 4. 0 = the speed drops to zero at once, without a ramp. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RAMP_RUN_PFRK1000` | 1.5 | BOOL | Bit 5. 0 = the speed stays as it is now. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_SP_EN_PFRK1000` | 1.6 | BOOL | Bit 6. 0 = the setpoint counts as zero and the drive slows down on the ramp. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RST_PFRK1000` | 1.7 | BOOL | Bit 7. A change from 0 to 1 resets the fault. Only with *Control bits in the PLC*: separate named signals |
| `Q_SPD_SP_PFRK1000` | 2–3 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_AT_SPD_PFRK1000` | 0.0 | BOOL | Bit 8. 1 = the set speed has been reached. Only with *Control bits in the PLC*: separate named signals |
| `I_ZSW_PFRK1000` | 0–1 | WORD | Bit 3 fault, bit 7 warning, bit 8 speed reached. Only with *Control bits in the PLC*: one word (WORD) |
| `I_CTRL_REQ_PFRK1000` | 0.1 | BOOL | Bit 9. 1 = the drive expects control from the PLC. Only with *Control bits in the PLC*: separate named signals |
| `I_FWD_FB_PFRK1000` | 0.3 | BOOL | Bit 11. 1 = running forwards. Only with *Control bits in the PLC*: separate named signals |
| `I_REV_FB_PFRK1000` | 0.4 | BOOL | Bit 12. 1 = running backwards. Only with *Control bits in the PLC*: separate named signals |
| `I_RDY_ON_PFRK1000` | 1.0 | BOOL | Bit 0. 1 = can be switched on: powered, no fault and not inhibited. Only with *Control bits in the PLC*: separate named signals |
| `I_ON_STS_PFRK1000` | 1.1 | BOOL | Bit 1. 1 = switched on by bit 0. Only with *Control bits in the PLC*: separate named signals |
| `I_RUN_FB_PFRK1000` | 1.2 | BOOL | Bit 2. 1 = the drive runs and follows the speed setpoint. Only with *Control bits in the PLC*: separate named signals |
| `I_FLT_PFRK1000` | 1.3 | BOOL | Bit 3. 1 = fault, the drive stands still. Control bit 7 resets it. Only with *Control bits in the PLC*: separate named signals |
| `I_NO_COAST_PFRK1000` | 1.4 | BOOL | Bit 4. 0 = the motor is cut off by control bit 1. Only with *Control bits in the PLC*: separate named signals |
| `I_NO_QSTOP_PFRK1000` | 1.5 | BOOL | Bit 5. 0 = the quick stop from control bit 2 is active. Only with *Control bits in the PLC*: separate named signals |
| `I_ON_INH_PFRK1000` | 1.6 | BOOL | Bit 6. 1 = cannot be switched on until control bit 0 returns to 0. Only with *Control bits in the PLC*: separate named signals |
| `I_WARN_PFRK1000` | 1.7 | BOOL | Bit 7. 1 = the motor is overheating, but the drive still runs. Only with *Control bits in the PLC*: separate named signals |
| `I_SPD_ACT_PFRK1000` | 2–3 | INT | Actual speed. 16384 = 100% |
| `I_CURR_ACT_PFRK1000` | 4–5 | INT | Motor current [0,1% In] |

</details>

<details>
<summary><b>Advanced inverter, simple bits and ramp from the PLC</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_PO1_PFRK1000` | 0–1 | WORD | Control: 16#0006 = run, 16#0040 = reset. Only with *Control bits in the PLC*: one word (WORD) |
| `Q_INHIBIT_PFRK1000` | 1.0 | BOOL | Bit 0. 1 = the drive is inhibited. Set 0 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_QSTOP_PFRK1000` | 1.1 | BOOL | Bit 1. 0 = fastest braking. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RUN_PFRK1000` | 1.2 | BOOL | Bit 2. 1 = runs at the set speed, 0 = brakes on the ramp. Only with *Control bits in the PLC*: separate named signals |
| `Q_RST_PFRK1000` | 1.6 | BOOL | Bit 6. A change from 0 to 1 resets the fault. Only with *Control bits in the PLC*: separate named signals |
| `Q_SPD_SP_PFRK1000` | 2–3 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |
| `Q_RAMP_T_PFRK1000` | 4–5 | INT | Ramp [ms], 0 = from the parameter |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_STATE_PFRK1000` | 0 | BYTE | 2 stopped, 4 running; with a fault 84 overload, 8 motor blocked. Only with *Control bits in the PLC*: separate named signals |
| `I_PI1_PFRK1000` | 0–1 | WORD | Bit 5 fault, bits 8–15 state or fault code. Only with *Control bits in the PLC*: one word (WORD) |
| `I_RUN_FB_PFRK1000` | 1.0 | BOOL | Bit 0. 1 = the drive runs and follows the speed setpoint. Only with *Control bits in the PLC*: separate named signals |
| `I_RDY_PFRK1000` | 1.1 | BOOL | Bit 1. 1 = powered and without a fault. Only with *Control bits in the PLC*: separate named signals |
| `I_PD_OK_PFRK1000` | 1.2 | BOOL | Bit 2. 1 = the drive accepts data from the PLC. Only with *Control bits in the PLC*: separate named signals |
| `I_FLT_PFRK1000` | 1.5 | BOOL | Bit 5. 1 = fault, the drive stands still. Control bit 6 resets it. Only with *Control bits in the PLC*: separate named signals |
| `I_CURR_ACT_PFRK1000` | 2–3 | INT | Motor current [0,1% In] |
| `I_PI3_PFRK1000` | 4–5 | WORD | Reserved, always 0. Only with *Control bits in the PLC*: one word (WORD) |

</details>

<details>
<summary><b>Soft starter (BOOL, also AS-i)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_FWD_PFRK1000` | 0.0 | BOOL | Runs forward as long as the bit is 1 |
| `Q_REV_PFRK1000` | 0.1 | BOOL | Runs in reverse. Both directions at once mean stop. Only with *Reversing operation* |
| `Q_RST_PFRK1000` | 0.2 | BOOL | Edge resets the fault |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_STATE_0_PFRK1000` | 0.0 | BOOL | State_1/State_0: 00 fault, 01 ready |
| `I_STATE_1_PFRK1000` | 0.1 | BOOL | 10 running with warning, 11 running |

</details>

<details>
<summary><b>Contactor / direct on line (BOOL)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_RUN_PFRK1000` | 0.0 | BOOL | Runs the drive forward as long as the bit is 1 |
| `Q_REV_PFRK1000` | 0.1 | BOOL | Runs in reverse. Both directions at once mean stop. Only with *Reversing operation* |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_MS_OK_PFRK1000` | 0.0 | BOOL | Drops to 0 after an overload. Motor circuit breaker on |

</details>

<details>
<summary><b>All settings (29)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Pallet | 1200 × 800 mm | 1200 × 800 mm; 1200 × 1000 mm; 800 × 600 mm |
| The crane is at | the outlet | the outlet; the inlet |
| Length | 1.5 m | 0.8–6 m |
| Width | 0.8 m | 0.5–2.5 m |
| Transport height | 0.5 m | 0.2–2 m |
| Speed 100% | 0.2 m/s | 0.05–3 m/s |
| Drive: Ramp 0–100% | 0.4 s | 0–10 s |
| Drive | Basic inverter, terminal control (BOOL) | Basic inverter (start, speed, status); Basic inverter, terminal control (BOOL); Advanced inverter (start, speed, status); Advanced inverter, drive profile bits (telegram 1); Advanced inverter, profile bits and motor current; Advanced inverter, simple bits and ramp from the PLC; Soft starter (BOOL, also AS-i); Contactor / direct on line (BOOL); Always on (no I/O) |
| Drive: Control bits in the PLC | separate named signals | separate named signals; one word (WORD) |
| Drive: Control from the PLC | start and direction, always 100% | start and direction, always 100%; start, direction, FAST/SLOW; speed in percent (SINT) |
| Drive: Control from the PLC | start, always 100% | start, always 100%; start, FAST/SLOW |
| Drive: Motor power | match to the load | match to the load; 0,12 kW; 0,18 kW; 0,25 kW; 0,37 kW; 0,55 kW; 0,75 kW; 1,1 kW; 1,5 kW; 2,2 kW; 3 kW; 4 kW |
| Drive: Permitted load (0 = no check) | 1500 kg | 0–5000 kg |
| Drive: Deceleration ramp (0 = same as start) | 0 s | 0–10 s |
| Drive: FAST speed | 100 % | 5–100 % |
| Drive: SLOW speed | 50 % | 5–100 % |
| Drive: Ramp smoothing (S-curve) | 0 % | 0–100 % |
| Drive: Minimum speed | 0 % | 0–100 % |
| Drive: Maximum speed | 100 % | 5–100 % |
| Drive: When start is removed | on the ramp | on the ramp; coasting |
| Drive: Brake release time | 0 s | 0–2 s |
| Drive: Rated motor current (0 = from the power) | 0 A | 0–30 A |
| Drive: Current limit | 150 % | 50–200 % |
| Drive: Trip time when blocked | 1 s | 0.1–10 s |
| Drive: Automatic fault reset, attempts | 0 | 0–5 |
| Drive: Reversing operation | off | on, off |
| Drive: Safety zone (STO) | – |  |
| Support legs | on | on, off |
| Leg bracing | Automatic, by height | Automatic, by height; None; H frame; Truss |

</details>

↑ Top · [All devices](../devices.md)

## Pallet transfer 90°

<img src="../img/pxfer.webp" width="420" alt="Pallet transfer 90°">

A roller section with chains that rise between the rollers and carry a pallet out at a right angle.

### What you can do

- Stop a pallet on it, raise the chains, move the pallet out and lower the chains.
- Set the lifting time and the chain speed.
- Choose one of the drives below. The program assigns the matching signals and address size. A basic inverter has a few settings, an advanced one also has speed limits, an S-curve, a current limit, a brake and automatic fault reset.
- Set the *Permitted load* and see what your program does when the drive overheats, or stop the motor with *Block drive*.
- With a geared motor, choose the *Motor power*. The panel shows the recommended power for the load, the highest load for the chosen motor and the whole calculation.

**Simulate fault:** The rollers and chains stop. Lifting still works. The drive stops and reports a fault in its own way, for example by a bit, a state or a fault code.

### Signals

#### Signals of the device

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_RAISE_PXFR1000` | 0.0 | BOOL | Raises the chains above the rollers |
| `Q_CHAIN_L_PXFR1000` | 0.1 | BOOL | Chains run to the left |
| `Q_CHAIN_R_PXFR1000` | 0.2 | BOOL | Chains run to the right |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_LS_UP_PXFR1000` | 0.0 | BOOL | Upper end position |
| `I_LS_DN_PXFR1000` | 0.1 | BOOL | Lower end position |

#### Signals of the drive

The default is *Basic inverter, terminal control (BOOL)*. Open another one to see its signals.

<details open>
<summary><b>Basic inverter, terminal control (BOOL)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_FWD_PXFR1000` | 2.0 | BOOL | Runs forward as long as the bit is 1 |
| `Q_REV_PXFR1000` | 2.1 | BOOL | Runs in reverse. Both directions at once mean stop. Only with *Reversing operation* |
| `Q_RST_PXFR1000` | 2.2 | BOOL | Edge resets the fault |
| `Q_FAST_PXFR1000` | 2.3 | BOOL | Selects the speed. 0 = slow speed, 1 = 100%. Only with *Control from the PLC*: start, FAST/SLOW |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_RDY_PXFR1000` | 2.0 | BOOL | Ready: powered and without a fault |
| `I_FLT_PXFR1000` | 2.2 | BOOL | Fault: the drive is switched off |

</details>

<details>
<summary><b>Basic inverter (start, speed, status)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_RUN_PXFR1000` | 2.0 | BOOL | Runs the drive forward as long as the bit is 1 |
| `Q_REV_PXFR1000` | 2.1 | BOOL | Runs in reverse. Both directions at once mean stop. Only with *Reversing operation* |
| `Q_RST_PXFR1000` | 2.2 | BOOL | Edge resets the fault |
| `Q_SPD_SP_PXFR1000` | 4–5 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_RDY_PXFR1000` | 2.0 | BOOL | Ready: powered and without a fault |
| `I_RUN_FB_PXFR1000` | 2.1 | BOOL | Running feedback. The drive is turning |
| `I_FLT_PXFR1000` | 2.2 | BOOL | Fault: the drive is switched off |
| `I_AT_SPD_PXFR1000` | 2.3 | BOOL | The set speed has been reached |
| `I_SPD_ACT_PXFR1000` | 4–5 | INT | Actual speed. 16384 = 100% |

</details>

<details>
<summary><b>Advanced inverter (start, speed, status)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_RUN_PXFR1000` | 2.0 | BOOL | Runs the drive forward as long as the bit is 1 |
| `Q_REV_PXFR1000` | 2.1 | BOOL | Runs in reverse. Both directions at once mean stop. Only with *Reversing operation* |
| `Q_RST_PXFR1000` | 2.2 | BOOL | Edge resets the fault |
| `Q_SPD_SP_PXFR1000` | 4–5 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_RDY_PXFR1000` | 2.0 | BOOL | Ready: powered and without a fault |
| `I_RUN_FB_PXFR1000` | 2.1 | BOOL | Running feedback. The drive is turning |
| `I_FLT_PXFR1000` | 2.2 | BOOL | Fault: the drive is switched off |
| `I_AT_SPD_PXFR1000` | 2.3 | BOOL | The set speed has been reached |
| `I_WARN_PXFR1000` | 2.4 | BOOL | 1 = the motor is overheating, but the drive still runs |
| `I_SPD_ACT_PXFR1000` | 4–5 | INT | Actual speed. 16384 = 100% |

</details>

<details>
<summary><b>Advanced inverter, drive profile bits (telegram 1)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_STW1_PXFR1000` | 2–3 | WORD | Control word: 16#047E, then 16#047F. Only with *Control bits in the PLC*: one word (WORD) |
| `Q_PLC_CTRL_PXFR1000` | 2.2 | BOOL | Bit 10. 1 = the drive follows the PLC. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_DIR_REV_PXFR1000` | 2.3 | BOOL | Bit 11. 1 = runs backwards. Only with *Reversing operation* |
| `Q_ON_PXFR1000` | 3.0 | BOOL | Bit 0. 1 = switches the drive on, 0 = brakes and switches it off. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_COAST_PXFR1000` | 3.1 | BOOL | Bit 1. 0 = cuts off the motor at once. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_QSTOP_PXFR1000` | 3.2 | BOOL | Bit 2. 0 = fastest braking. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_OP_EN_PXFR1000` | 3.3 | BOOL | Bit 3. 1 = the motor may turn. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RAMP_EN_PXFR1000` | 3.4 | BOOL | Bit 4. 0 = the speed drops to zero at once, without a ramp. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RAMP_RUN_PXFR1000` | 3.5 | BOOL | Bit 5. 0 = the speed stays as it is now. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_SP_EN_PXFR1000` | 3.6 | BOOL | Bit 6. 0 = the setpoint counts as zero and the drive slows down on the ramp. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RST_PXFR1000` | 3.7 | BOOL | Bit 7. A change from 0 to 1 resets the fault. Only with *Control bits in the PLC*: separate named signals |
| `Q_SPD_SP_PXFR1000` | 4–5 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_SPD_OK_PXFR1000` | 2.0 | BOOL | Bit 8. 1 = the speed is within 10% of the setpoint. Only with *Control bits in the PLC*: separate named signals |
| `I_ZSW1_PXFR1000` | 2–3 | WORD | Bit 3 fault, bit 7 warning. Only with *Control bits in the PLC*: one word (WORD) |
| `I_CTRL_REQ_PXFR1000` | 2.1 | BOOL | Bit 9. 1 = the drive expects control from the PLC. Only with *Control bits in the PLC*: separate named signals |
| `I_AT_SPD_PXFR1000` | 2.2 | BOOL | Bit 10. 1 = the set speed has been reached. Only with *Control bits in the PLC*: separate named signals |
| `I_CURR_OK_PXFR1000` | 2.3 | BOOL | Bit 11. 0 = the drive has reached its current limit. Only with *Control bits in the PLC*: separate named signals |
| `I_MTR_OK_PXFR1000` | 2.5 | BOOL | Bit 13. 0 = the motor is too hot. Only with *Control bits in the PLC*: separate named signals |
| `I_FWD_FB_PXFR1000` | 2.6 | BOOL | Bit 14. 1 = running forwards or stopped. Only with *Control bits in the PLC*: separate named signals |
| `I_INV_OK_PXFR1000` | 2.7 | BOOL | Bit 15. 1 = the inverter is not overloaded. Always 1 in the simulation. Only with *Control bits in the PLC*: separate named signals |
| `I_RDY_ON_PXFR1000` | 3.0 | BOOL | Bit 0. 1 = can be switched on: powered, no fault and not inhibited. Only with *Control bits in the PLC*: separate named signals |
| `I_ON_STS_PXFR1000` | 3.1 | BOOL | Bit 1. 1 = switched on by bit 0. Only with *Control bits in the PLC*: separate named signals |
| `I_RUN_FB_PXFR1000` | 3.2 | BOOL | Bit 2. 1 = the drive runs and follows the speed setpoint. Only with *Control bits in the PLC*: separate named signals |
| `I_FLT_PXFR1000` | 3.3 | BOOL | Bit 3. 1 = fault, the drive stands still. Control bit 7 resets it. Only with *Control bits in the PLC*: separate named signals |
| `I_NO_COAST_PXFR1000` | 3.4 | BOOL | Bit 4. 0 = the motor is cut off by control bit 1. Only with *Control bits in the PLC*: separate named signals |
| `I_NO_QSTOP_PXFR1000` | 3.5 | BOOL | Bit 5. 0 = the quick stop from control bit 2 is active. Only with *Control bits in the PLC*: separate named signals |
| `I_ON_INH_PXFR1000` | 3.6 | BOOL | Bit 6. 1 = cannot be switched on until control bit 0 returns to 0. Only with *Control bits in the PLC*: separate named signals |
| `I_WARN_PXFR1000` | 3.7 | BOOL | Bit 7. 1 = the motor is overheating, but the drive still runs. Only with *Control bits in the PLC*: separate named signals |
| `I_SPD_ACT_PXFR1000` | 4–5 | INT | Actual speed. 16384 = 100% |

</details>

<details>
<summary><b>Advanced inverter, profile bits and motor current</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_STW_PXFR1000` | 2–3 | WORD | Control word: 16#047E, then 16#047F. Only with *Control bits in the PLC*: one word (WORD) |
| `Q_PLC_CTRL_PXFR1000` | 2.2 | BOOL | Bit 10. 1 = the drive follows the PLC. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_DIR_REV_PXFR1000` | 2.4 | BOOL | Bit 12. 1 = runs backwards. Only with *Reversing operation* |
| `Q_ON_PXFR1000` | 3.0 | BOOL | Bit 0. 1 = switches the drive on, 0 = brakes and switches it off. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_COAST_PXFR1000` | 3.1 | BOOL | Bit 1. 0 = cuts off the motor at once. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_QSTOP_PXFR1000` | 3.2 | BOOL | Bit 2. 0 = fastest braking. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_OP_EN_PXFR1000` | 3.3 | BOOL | Bit 3. 1 = the motor may turn. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RAMP_EN_PXFR1000` | 3.4 | BOOL | Bit 4. 0 = the speed drops to zero at once, without a ramp. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RAMP_RUN_PXFR1000` | 3.5 | BOOL | Bit 5. 0 = the speed stays as it is now. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_SP_EN_PXFR1000` | 3.6 | BOOL | Bit 6. 0 = the setpoint counts as zero and the drive slows down on the ramp. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RST_PXFR1000` | 3.7 | BOOL | Bit 7. A change from 0 to 1 resets the fault. Only with *Control bits in the PLC*: separate named signals |
| `Q_SPD_SP_PXFR1000` | 4–5 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_AT_SPD_PXFR1000` | 2.0 | BOOL | Bit 8. 1 = the set speed has been reached. Only with *Control bits in the PLC*: separate named signals |
| `I_ZSW_PXFR1000` | 2–3 | WORD | Bit 3 fault, bit 7 warning, bit 8 speed reached. Only with *Control bits in the PLC*: one word (WORD) |
| `I_CTRL_REQ_PXFR1000` | 2.1 | BOOL | Bit 9. 1 = the drive expects control from the PLC. Only with *Control bits in the PLC*: separate named signals |
| `I_FWD_FB_PXFR1000` | 2.3 | BOOL | Bit 11. 1 = running forwards. Only with *Control bits in the PLC*: separate named signals |
| `I_REV_FB_PXFR1000` | 2.4 | BOOL | Bit 12. 1 = running backwards. Only with *Control bits in the PLC*: separate named signals |
| `I_RDY_ON_PXFR1000` | 3.0 | BOOL | Bit 0. 1 = can be switched on: powered, no fault and not inhibited. Only with *Control bits in the PLC*: separate named signals |
| `I_ON_STS_PXFR1000` | 3.1 | BOOL | Bit 1. 1 = switched on by bit 0. Only with *Control bits in the PLC*: separate named signals |
| `I_RUN_FB_PXFR1000` | 3.2 | BOOL | Bit 2. 1 = the drive runs and follows the speed setpoint. Only with *Control bits in the PLC*: separate named signals |
| `I_FLT_PXFR1000` | 3.3 | BOOL | Bit 3. 1 = fault, the drive stands still. Control bit 7 resets it. Only with *Control bits in the PLC*: separate named signals |
| `I_NO_COAST_PXFR1000` | 3.4 | BOOL | Bit 4. 0 = the motor is cut off by control bit 1. Only with *Control bits in the PLC*: separate named signals |
| `I_NO_QSTOP_PXFR1000` | 3.5 | BOOL | Bit 5. 0 = the quick stop from control bit 2 is active. Only with *Control bits in the PLC*: separate named signals |
| `I_ON_INH_PXFR1000` | 3.6 | BOOL | Bit 6. 1 = cannot be switched on until control bit 0 returns to 0. Only with *Control bits in the PLC*: separate named signals |
| `I_WARN_PXFR1000` | 3.7 | BOOL | Bit 7. 1 = the motor is overheating, but the drive still runs. Only with *Control bits in the PLC*: separate named signals |
| `I_SPD_ACT_PXFR1000` | 4–5 | INT | Actual speed. 16384 = 100% |
| `I_CURR_ACT_PXFR1000` | 6–7 | INT | Motor current [0,1% In] |

</details>

<details>
<summary><b>Advanced inverter, simple bits and ramp from the PLC</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_PO1_PXFR1000` | 2–3 | WORD | Control: 16#0006 = run, 16#0040 = reset. Only with *Control bits in the PLC*: one word (WORD) |
| `Q_INHIBIT_PXFR1000` | 3.0 | BOOL | Bit 0. 1 = the drive is inhibited. Set 0 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_QSTOP_PXFR1000` | 3.1 | BOOL | Bit 1. 0 = fastest braking. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RUN_PXFR1000` | 3.2 | BOOL | Bit 2. 1 = runs at the set speed, 0 = brakes on the ramp. Only with *Control bits in the PLC*: separate named signals |
| `Q_RST_PXFR1000` | 3.6 | BOOL | Bit 6. A change from 0 to 1 resets the fault. Only with *Control bits in the PLC*: separate named signals |
| `Q_SPD_SP_PXFR1000` | 4–5 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |
| `Q_RAMP_T_PXFR1000` | 6–7 | INT | Ramp [ms], 0 = from the parameter |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_STATE_PXFR1000` | 2 | BYTE | 2 stopped, 4 running; with a fault 84 overload, 8 motor blocked. Only with *Control bits in the PLC*: separate named signals |
| `I_PI1_PXFR1000` | 2–3 | WORD | Bit 5 fault, bits 8–15 state or fault code. Only with *Control bits in the PLC*: one word (WORD) |
| `I_RUN_FB_PXFR1000` | 3.0 | BOOL | Bit 0. 1 = the drive runs and follows the speed setpoint. Only with *Control bits in the PLC*: separate named signals |
| `I_RDY_PXFR1000` | 3.1 | BOOL | Bit 1. 1 = powered and without a fault. Only with *Control bits in the PLC*: separate named signals |
| `I_PD_OK_PXFR1000` | 3.2 | BOOL | Bit 2. 1 = the drive accepts data from the PLC. Only with *Control bits in the PLC*: separate named signals |
| `I_FLT_PXFR1000` | 3.5 | BOOL | Bit 5. 1 = fault, the drive stands still. Control bit 6 resets it. Only with *Control bits in the PLC*: separate named signals |
| `I_CURR_ACT_PXFR1000` | 4–5 | INT | Motor current [0,1% In] |
| `I_PI3_PXFR1000` | 6–7 | WORD | Reserved, always 0. Only with *Control bits in the PLC*: one word (WORD) |

</details>

<details>
<summary><b>Soft starter (BOOL, also AS-i)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_FWD_PXFR1000` | 2.0 | BOOL | Runs forward as long as the bit is 1 |
| `Q_REV_PXFR1000` | 2.1 | BOOL | Runs in reverse. Both directions at once mean stop. Only with *Reversing operation* |
| `Q_RST_PXFR1000` | 2.2 | BOOL | Edge resets the fault |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_STATE_0_PXFR1000` | 2.0 | BOOL | State_1/State_0: 00 fault, 01 ready |
| `I_STATE_1_PXFR1000` | 2.1 | BOOL | 10 running with warning, 11 running |

</details>

<details>
<summary><b>Contactor / direct on line (BOOL)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_RUN_PXFR1000` | 2.0 | BOOL | Runs the drive forward as long as the bit is 1 |
| `Q_REV_PXFR1000` | 2.1 | BOOL | Runs in reverse. Both directions at once mean stop. Only with *Reversing operation* |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_MS_OK_PXFR1000` | 2.0 | BOOL | Drops to 0 after an overload. Motor circuit breaker on |

</details>

<details>
<summary><b>All settings (29)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Length | 1.3 m | 0.8–6 m |
| Width | 0.9 m | 0.5–2.5 m |
| Transport height | 0.5 m | 0.2–2 m |
| Chain speed | 0.2 m/s | 0.05–1 m/s |
| Lifting time | 1500 ms | 200–5000 ms |
| Speed 100% | 0.2 m/s | 0.05–3 m/s |
| Drive: Ramp 0–100% | 0.4 s | 0–10 s |
| Drive | Basic inverter, terminal control (BOOL) | Basic inverter (start, speed, status); Basic inverter, terminal control (BOOL); Advanced inverter (start, speed, status); Advanced inverter, drive profile bits (telegram 1); Advanced inverter, profile bits and motor current; Advanced inverter, simple bits and ramp from the PLC; Soft starter (BOOL, also AS-i); Contactor / direct on line (BOOL); Always on (no I/O) |
| Drive: Control bits in the PLC | separate named signals | separate named signals; one word (WORD) |
| Drive: Control from the PLC | start and direction, always 100% | start and direction, always 100%; start, direction, FAST/SLOW; speed in percent (SINT) |
| Drive: Control from the PLC | start, always 100% | start, always 100%; start, FAST/SLOW |
| Drive: Motor power | match to the load | match to the load; 0,12 kW; 0,18 kW; 0,25 kW; 0,37 kW; 0,55 kW; 0,75 kW; 1,1 kW; 1,5 kW; 2,2 kW; 3 kW; 4 kW |
| Drive: Permitted load (0 = no check) | 1500 kg | 0–5000 kg |
| Drive: Deceleration ramp (0 = same as start) | 0 s | 0–10 s |
| Drive: FAST speed | 100 % | 5–100 % |
| Drive: SLOW speed | 50 % | 5–100 % |
| Drive: Ramp smoothing (S-curve) | 0 % | 0–100 % |
| Drive: Minimum speed | 0 % | 0–100 % |
| Drive: Maximum speed | 100 % | 5–100 % |
| Drive: When start is removed | on the ramp | on the ramp; coasting |
| Drive: Brake release time | 0 s | 0–2 s |
| Drive: Rated motor current (0 = from the power) | 0 A | 0–30 A |
| Drive: Current limit | 150 % | 50–200 % |
| Drive: Trip time when blocked | 1 s | 0.1–10 s |
| Drive: Automatic fault reset, attempts | 0 | 0–5 |
| Drive: Reversing operation | off | on, off |
| Drive: Safety zone (STO) | – |  |
| Support legs | on | on, off |
| Leg bracing | Automatic, by height | Automatic, by height; None; H frame; Truss |

</details>

↑ Top · [All devices](../devices.md)

## Pallet turntable

<img src="../img/pturn.webp" width="420" alt="Pallet turntable">

A platform with heavy rollers that turns a pallet by 90° and hands it over in another direction.

### What you can do

- Set the rotation and roller speed.
- Connect conveyors on up to four sides.
- Set the *Permitted load* and see what your program does when the drive overheats, or stop the motor with *Block drive*.

**Simulate fault:** Rotation and rollers stop, and FLT turns on. Clear the fault and reset it with an edge of RST.

### Signals

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_TURN_0_PTRN1000` | 0.0 | BOOL | Rotates to 0° |
| `Q_TURN_90_PTRN1000` | 0.1 | BOOL | Rotates to 90° |
| `Q_ROLL_FWD_PTRN1000` | 0.4 | BOOL | Runs the rollers of the platform forward |
| `Q_ROLL_REV_PTRN1000` | 0.5 | BOOL | Runs the rollers of the platform in reverse |
| `Q_RST_PTRN1000` | 0.6 | BOOL | Edge resets the fault |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_POS_0_PTRN1000` | 0.0 | BOOL | Position 0° reached |
| `I_POS_90_PTRN1000` | 0.1 | BOOL | Position 90° reached |
| `I_FLT_PTRN1000` | 0.6 | BOOL | Fault: the drive is switched off. Rotation drive off |
| `I_ANGLE_PTRN1000` | 2–3 | INT | Actual angle [0.1°] |

<details>
<summary><b>All settings (7)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Diameter / length | 1.5 m | 0.8–3 m |
| Width | 0.9 m | 0.5–2.5 m |
| Transport height | 0.5 m | 0.2–2 m |
| Roller speed | 0.2 m/s | 0.05–1 m/s |
| Drive: Rotation speed | 20 °/s | 5–60 °/s |
| Drive: Permitted load (0 = no check) | 1500 kg | 0–5000 kg |
| Drive: Safety zone (STO) | – |  |

</details>

↑ Top · [All devices](../devices.md)

## Pallet lift

<img src="../img/plift.webp" width="420" alt="Pallet lift">

A lift for loaded pallets: four posts, a geared motor on top and a carriage raised by chains.

### What you can do

- Choose the conveyor on the carriage: rollers for pallets lengthwise or chains for pallets crosswise. It fits the pallet conveyors and snaps to them at every level.
- Enter the largest height of the load with the pallet. The frame ends at least 0.35 m above it.
- Control it in the same way as the vertical lift: servo, direction bits, positioner, or a simple lift with level sensors.
- Place your own sensors on the carriage. They travel with it, so they see the pallet at every level.
- Use the clearance sensors on both sides to stop the lift when the load sticks out.
- Set the *Permitted load* and see what your program does when the drive overheats, or stop the motor with *Block drive*.

**Simulate fault:** The axis and the conveyor on the carriage stop and a fault is reported. Clear it and then reset it.

### Signals

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_EN_PLFT1000` | 0.0 | BOOL | Enables positioning. MC_Power.Enable. Only with *Drive and control*: PLCopen servo (MC_ blocks in the PLC) |
| `Q_PO1_CTRL_PLFT1000` | 0–1 | WORD | Bits 0 and 1 enable, 4/5 jog up/down, 7 start, 8 fault reset. Only with *Drive and control*: Positioning servo, 8 data words (PROFINET) |
| `Q_CW_6040_PLFT1000` | 0–1 | WORD | Start-up: 16#0006, 16#0007, 16#000F, bit 4 new position, bit 7 reset. Only with *Drive and control*: CiA 402 / IEC 61800-7-201 profile (EtherCAT) |
| `Q_UP_PLFT1000` | 0.0 | BOOL | Drives up as long as the bit is 1. Only with *Drive and control*: Simple lift: plain motor and level sensors or Direction bits + position sensors |
| `Q_HOME_PLFT1000` | 0.1 | BOOL | Drives to the lowest level and sets the position. With an absolute encoder it is done at once. MC_Home.Execute. Only with *Drive and control*: PLCopen servo (MC_ blocks in the PLC) |
| `Q_DN_PLFT1000` | 0.1 | BOOL | Drives down as long as the bit is 1. Only with *Drive and control*: Simple lift: plain motor and level sensors or Direction bits + position sensors |
| `Q_MOVE_ABS_PLFT1000` | 0.2 | BOOL | Moves to the position POS_SP. MC_MoveAbsolute.Execute. Only with *Drive and control*: PLCopen servo (MC_ blocks in the PLC) |
| `Q_SLOW_PLFT1000` | 0.2 | BOOL | Reduced speed. 20% speed. Only with *Drive and control*: Simple lift: plain motor and level sensors or Direction bits + position sensors |
| `Q_MOVE_REL_PLFT1000` | 0.3 | BOOL | Moves by the distance DIST_SP, negative = down. MC_MoveRelative.Execute. Only with *Drive and control*: PLCopen servo (MC_ blocks in the PLC) |
| `Q_EN_PLFT1000` | 0.3 | BOOL | Enables positioning. Only with *Drive and control*: Positioner: setpoint and actual [mm] |
| `Q_MOVE_VEL_PLFT1000` | 0.4 | BOOL | Moves at the speed SPD_SP until another command, negative = down. MC_MoveVelocity.Execute. Only with *Drive and control*: PLCopen servo (MC_ blocks in the PLC) |
| `Q_ROLL_FWD_PLFT1000` | 0.4 | BOOL | Runs the conveyor on the carriage forward. Only with *Drive and control*: Simple lift: plain motor and level sensors or Direction bits + position sensors or Positioner: setpoint and actual [mm] |
| `Q_HALT_PLFT1000` | 0.5 | BOOL | Brakes to standstill. A new command can take over. MC_Halt.Execute. Only with *Drive and control*: PLCopen servo (MC_ blocks in the PLC) |
| `Q_ROLL_REV_PLFT1000` | 0.5 | BOOL | Runs the conveyor on the carriage in reverse. Only with *Drive and control*: Simple lift: plain motor and level sensors or Direction bits + position sensors or Positioner: setpoint and actual [mm] |
| `Q_STOP_PLFT1000` | 0.6 | BOOL | Push button. MC_Stop.Execute. Only with *Drive and control*: PLCopen servo (MC_ blocks in the PLC) |
| `Q_RST_PLFT1000` | 0.6 | BOOL | Edge resets the fault. Only with *Drive and control*: Simple lift: plain motor and level sensors or Direction bits + position sensors or Positioner: setpoint and actual [mm] |
| `Q_RST_PLFT1000` | 0.7 | BOOL | MC_Reset.Execute. Only with *Drive and control*: PLCopen servo (MC_ blocks in the PLC) |
| `Q_JOG_FWD_PLFT1000` | 1.0 | BOOL | Moves up as long as the bit is 1. MC_MoveJog.JogForward: up. Only with *Drive and control*: PLCopen servo (MC_ blocks in the PLC) |
| `Q_JOG_REV_PLFT1000` | 1.1 | BOOL | Moves down as long as the bit is 1. MC_MoveJog.JogBackward: down. Only with *Drive and control*: PLCopen servo (MC_ blocks in the PLC) |
| `Q_FOLLOW_PLFT1000` | 1.2 | BOOL | As long as the bit is 1, the lift follows POS_SP continuously. The axis follows the position of an axis in the PLC. Only with *Drive and control*: PLCopen servo (MC_ blocks in the PLC) |
| `Q_ROLL_FWD_PLFT1000` | 1.4 | BOOL | Runs the conveyor on the carriage forward. Only with *Conveyor direction*: both ways or forward only and *Drive and control*: PLCopen servo (MC_ blocks in the PLC) |
| `Q_ROLL_REV_PLFT1000` | 1.5 | BOOL | Runs the conveyor on the carriage in reverse. Only with *Conveyor direction*: both ways or reverse only and *Drive and control*: PLCopen servo (MC_ blocks in the PLC) |
| `Q_PO2_SPD_PLFT1000` | 2–3 | INT | Speed setpoint [mm/s], 0 = standstill. Only with *Drive and control*: Positioning servo, 8 data words (PROFINET) |
| `Q_MODE_6060_PLFT1000` | 2 | SINT | Operating mode. 1 position, 3 speed, 6 homing. Only with *Drive and control*: CiA 402 / IEC 61800-7-201 profile (EtherCAT) |
| `Q_POS_SP_PLFT1000` | 2–3 | INT | Target position [mm]. Only with *Drive and control*: Positioner: setpoint and actual [mm] |
| `Q_POS_SP_PLFT1000` | 4–7 | REAL | Target position. Position [mm] |
| `Q_PO3_ACC_PLFT1000` | 4–5 | INT | Acceleration [mm/s²], must be above 0. Only with *Drive and control*: Positioning servo, 8 data words (PROFINET) |
| `Q_PO4_DEC_PLFT1000` | 6–7 | INT | Deceleration [mm/s²], must be above 0. Only with *Drive and control*: Positioning servo, 8 data words (PROFINET) |
| `Q_DIST_SP_PLFT1000` | 8–11 | REAL | Distance of a relative move. Distance [mm]. Only with *Drive and control*: PLCopen servo (MC_ blocks in the PLC) |
| `Q_SPD_6081_PLFT1000` | 8–11 | DINT | Positioning speed [mm/s], 0 = standstill. Only with *Drive and control*: CiA 402 / IEC 61800-7-201 profile (EtherCAT) |
| `Q_PO6_MODE_PLFT1000` | 10–11 | INT | Operating mode. 100 jog, 200 speed, 300 homing, 400 position, 401 relative position. Only with *Drive and control*: Positioning servo, 8 data words (PROFINET) |
| `Q_SPD_SP_PLFT1000` | 12–15 | REAL | Speed setpoint. Velocity [mm/s], 0 = from the panel. Only with *Drive and control*: PLCopen servo (MC_ blocks in the PLC) |
| `Q_PO7_8_POS_PLFT1000` | 12–15 | DINT | Position setpoint [mm]. Only with *Drive and control*: Positioning servo, 8 data words (PROFINET) |
| `Q_ACC_6083_PLFT1000` | 12–15 | DINT | Acceleration [mm/s²], must be above 0. Only with *Drive and control*: CiA 402 / IEC 61800-7-201 profile (EtherCAT) |
| `Q_ACC_SP_PLFT1000` | 16–19 | REAL | Acceleration. Acceleration [mm/s²], 0 = from the panel. Only with *Drive and control*: PLCopen servo (MC_ blocks in the PLC) |
| `Q_ROLL_FWD_PLFT1000` | 16.0 | BOOL | Runs the conveyor on the carriage forward. Only with *Drive and control*: Positioning servo, 8 data words (PROFINET) |
| `Q_DEC_6084_PLFT1000` | 16–19 | DINT | Deceleration [mm/s²], must be above 0. Only with *Drive and control*: CiA 402 / IEC 61800-7-201 profile (EtherCAT) |
| `Q_ROLL_REV_PLFT1000` | 16.1 | BOOL | Runs the conveyor on the carriage in reverse. Only with *Drive and control*: Positioning servo, 8 data words (PROFINET) |
| `Q_DEC_SP_PLFT1000` | 20–23 | REAL | Deceleration. Deceleration [mm/s²], 0 = from the panel. Only with *Drive and control*: PLCopen servo (MC_ blocks in the PLC) |
| `Q_SPD_60FF_PLFT1000` | 20–23 | DINT | Speed setpoint. Mode 3 [mm/s]. Only with *Drive and control*: CiA 402 / IEC 61800-7-201 profile (EtherCAT) |
| `Q_ROLL_FWD_PLFT1000` | 24.0 | BOOL | Runs the conveyor on the carriage forward. Only with *Drive and control*: CiA 402 / IEC 61800-7-201 profile (EtherCAT) |
| `Q_ROLL_REV_PLFT1000` | 24.1 | BOOL | Runs the conveyor on the carriage in reverse. Only with *Drive and control*: CiA 402 / IEC 61800-7-201 profile (EtherCAT) |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_ON_STS_PLFT1000` | 0.0 | BOOL | MC_Power.Status. Only with *Drive and control*: PLCopen servo (MC_ blocks in the PLC) |
| `I_PI1_STS_PLFT1000` | 0–1 | WORD | Bits: 0 ready, 2 energized, 4 moving, 5 homed, 7 in position, 8 fault, 9 warning. Only with *Drive and control*: Positioning servo, 8 data words (PROFINET) |
| `I_SW_6041_PLFT1000` | 0–1 | WORD | 16#xx27 running, bit 3 fault, bit 10 target reached. Only with *Drive and control*: CiA 402 / IEC 61800-7-201 profile (EtherCAT) |
| `I_IN_POS_PLFT1000` | 0.0 | BOOL | Target position reached. Only with *Drive and control*: Positioner: setpoint and actual [mm] |
| `I_HOMED_PLFT1000` | 0.1 | BOOL | The axis knows its position. The position is known. Only with *Drive and control*: PLCopen servo (MC_ blocks in the PLC) |
| `I_DONE_PLFT1000` | 0.2 | BOOL | An item has been received. Done. Only with *Drive and control*: PLCopen servo (MC_ blocks in the PLC) |
| `I_LS_TOP_PLFT1000` | 0.2 | BOOL | Limit switch at the top, 1 = not reached. Limit switch, NC. Only with *Drive and control*: Simple lift: plain motor and level sensors |
| `I_BUSY_PLFT1000` | 0.3 | BOOL | Busy. Only with *Drive and control*: PLCopen servo (MC_ blocks in the PLC) |
| `I_LS_BOT_PLFT1000` | 0.3 | BOOL | Limit switch at the bottom, 1 = not reached. Limit switch, NC. Only with *Drive and control*: Simple lift: plain motor and level sensors |
| `I_ACTIVE_PLFT1000` | 0.4 | BOOL | Active. Only with *Drive and control*: PLCopen servo (MC_ blocks in the PLC) |
| `I_CMD_ABT_PLFT1000` | 0.5 | BOOL | A command was interrupted by another one, or the drive was switched off. CommandAborted. Only with *Drive and control*: PLCopen servo (MC_ blocks in the PLC) |
| `I_ERR_PLFT1000` | 0.6 | BOOL | Error. Only with *Drive and control*: PLCopen servo (MC_ blocks in the PLC) |
| `I_FLT_PLFT1000` | 0.6 | BOOL | Fault: the drive is switched off. Axis drive off. Only with *Drive and control*: Simple lift: plain motor and level sensors or Direction bits + position sensors or Positioner: setpoint and actual [mm] |
| `I_AT_SPD_PLFT1000` | 0.7 | BOOL | The set speed has been reached. InVelocity. Only with *Drive and control*: PLCopen servo (MC_ blocks in the PLC) |
| `I_GAP_BEG_PLFT1000` | 1.5 | BOOL | Clearance at the start of the platform. 1 = clear, 0 = something sticks out. Only with *Drive and control*: Simple lift: plain motor and level sensors or Direction bits + position sensors or Positioner: setpoint and actual [mm] |
| `I_GAP_BEG_PLFT1000` | 1.6 | BOOL | Clearance at the start of the platform. 1 = clear, 0 = something sticks out. Only with *Clearance sensors on both sides* and *Drive and control*: PLCopen servo (MC_ blocks in the PLC) |
| `I_GAP_END_PLFT1000` | 1.6 | BOOL | Clearance at the end of the platform. 1 = clear, 0 = something sticks out. Only with *Drive and control*: Simple lift: plain motor and level sensors or Direction bits + position sensors or Positioner: setpoint and actual [mm] |
| `I_GAP_END_PLFT1000` | 1.7 | BOOL | Clearance at the end of the platform. 1 = clear, 0 = something sticks out. Only with *Clearance sensors on both sides* and *Drive and control*: PLCopen servo (MC_ blocks in the PLC) |
| `I_ERR_ID_PLFT1000` | 2–3 | WORD | Number of the error, from the list for S7-1500. ErrorID. Only with *Drive and control*: PLCopen servo (MC_ blocks in the PLC) |
| `I_PI2_SPD_PLFT1000` | 2–3 | INT | Actual speed [mm/s]. Only with *Drive and control*: Positioning servo, 8 data words (PROFINET) |
| `I_MODE_6061_PLFT1000` | 2 | SINT | Active mode. Only with *Drive and control*: CiA 402 / IEC 61800-7-201 profile (EtherCAT) |
| `I_POS_ACT_PLFT1000` | 2–3 | INT | Actual position. Absolute encoder [mm]. Only with *Drive and control*: Direction bits + position sensors or Positioner: setpoint and actual [mm] |
| `I_POS_ACT_PLFT1000` | 4–7 | REAL | Actual position. Actual position [mm] |
| `I_PI3_FLT_PLFT1000` | 4–5 | WORD | High byte fault, low byte subfault; without a fault the FCB number. Only with *Drive and control*: Positioning servo, 8 data words (PROFINET) |
| `I_LS_1_PLFT1000` … `I_LS_2_PLFT1000` | 4.0 … 4.1 | BOOL | Position sensor. Only with *Drive and control*: Simple lift: plain motor and level sensors or Direction bits + position sensors or Positioner: setpoint and actual [mm] |
| `I_PI4_TORQ_PLFT1000` | 6–7 | INT | Actual torque [0.1%]. Only with *Drive and control*: Positioning servo, 8 data words (PROFINET) |
| `I_SPD_ACT_PLFT1000` | 8–11 | REAL | Actual speed [mm/s] |
| `I_PI6_MODE_PLFT1000` | 10–11 | INT | Active mode. Only with *Drive and control*: Positioning servo, 8 data words (PROFINET) |
| `I_AXIS_ST_PLFT1000` | 12–13 | INT | State of the axis. 0 disabled, 1 standstill, 2 homing, 3 discrete motion, 4 continuous motion, 5 stopping, 6 error stop, 7 synchronized motion. Only with *Drive and control*: PLCopen servo (MC_ blocks in the PLC) |
| `I_PI7_8_POS_PLFT1000` | 12–15 | DINT | Actual position [mm]. Only with *Drive and control*: Positioning servo, 8 data words (PROFINET) |
| `I_FLT_603F_PLFT1000` | 12–13 | WORD | Fault code. 16#2310 overload, 16#7121 motor blocked. Only with *Drive and control*: CiA 402 / IEC 61800-7-201 profile (EtherCAT) |
| `I_ALM_ID_PLFT1000` | 14–15 | INT | Cause of a drive fault. 1 overload, 2 motor blocked, 3 upper limit, 4 lower limit, 5 fault from the panel. Only with *Drive and control*: PLCopen servo (MC_ blocks in the PLC) |
| `I_GAP_BEG_PLFT1000` | 14.6 | BOOL | Clearance at the start of the platform. 1 = clear, 0 = something sticks out. Only with *Drive and control*: CiA 402 / IEC 61800-7-201 profile (EtherCAT) |
| `I_GAP_END_PLFT1000` | 14.7 | BOOL | Clearance at the end of the platform. 1 = clear, 0 = something sticks out. Only with *Drive and control*: CiA 402 / IEC 61800-7-201 profile (EtherCAT) |
| `I_LS_1_PLFT1000` … `I_LS_2_PLFT1000` | 15.0 … 16.1 | BOOL | Position sensor. Only with *Drive and control*: CiA 402 / IEC 61800-7-201 profile (EtherCAT) |
| `I_GAP_BEG_PLFT1000` | 16.6 | BOOL | Clearance at the start of the platform. 1 = clear, 0 = something sticks out. Only with *Drive and control*: Positioning servo, 8 data words (PROFINET) |
| `I_GAP_END_PLFT1000` | 16.7 | BOOL | Clearance at the end of the platform. 1 = clear, 0 = something sticks out. Only with *Drive and control*: Positioning servo, 8 data words (PROFINET) |
| `I_LS_1_PLFT1000` … `I_LS_2_PLFT1000` | 17.0 … 17.1 | BOOL | Position sensor. Only with *Drive and control*: Positioning servo, 8 data words (PROFINET) |

<details>
<summary><b>All settings (24)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Lift height | 5.2 m | 2–28 m |
| Largest height with the pallet | 1.8 m | 0.3–3 m |
| Conveyor on the carriage | roller, pallets lengthwise | roller, pallets lengthwise; chain, pallets crosswise |
| Conveyor direction | both ways | both ways; forward only; reverse only |
| Conveyors on the platform | one | one |
| Conveyor 1: sensors | none | none |
| Beam direction | from the bottom up | from the bottom up |
| Clearance check: Clearance sensors on both sides | on | on, off |
| Clearance check: Sensors on each side | 1 | 1–3 |
| Clearance check: Distance between the sensors | 0.4 m | 0.05–0.9 m |
| Clearance check: Offset at the start | 0.01 m | 0.01–0.15 m |
| Clearance check: Offset at the end | 0.01 m | 0.01–0.15 m |
| Conveyor length | 1.5 m | 1.3–3 m |
| Conveyor width | 0.9 m | 0.8–2.5 m |
| Levels [m] | 0.5; 3 | e.g. 0.8; 2.4; 4.0 |
| Level sensors | auto | text |
| Conveyor speed | 0.2 m/s | 0.05–1 m/s |
| Drive: Drive and control | PLCopen servo (MC_ blocks in the PLC) | PLCopen servo (MC_ blocks in the PLC); Positioning servo, 8 data words (PROFINET); CiA 402 / IEC 61800-7-201 profile (EtherCAT); Simple lift: plain motor and level sensors; Direction bits + position sensors; Positioner: setpoint and actual [mm] |
| Drive: Encoder | absolute | absolute; incremental, needs homing |
| Drive: Lifting capacity (0 = no check) | 1500 kg | 0–5000 kg |
| Drive: Travel speed | 0.25 m/s | 0.05–2 m/s |
| Drive: Axis speed | 0.3 m/s | 0.05–6 m/s |
| Drive: Axis acceleration | 0.4 m/s² | 0.1–5 m/s² |
| Drive: Safety zone (STO) | – |  |

</details>

↑ Top · [All devices](../devices.md)

## Pallet stand

<img src="../img/pstand.webp" width="420" alt="Pallet stand">

A stand on which a pallet rests on two rails. It leaves room underneath for a vehicle.

### What you can do

- Match the length, width and height to the pallet.

### Signals

**Signals:** none.

<details>
<summary><b>All settings (3)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Length | 1.2 m | 0.6–2.4 m |
| Width | 0.8 m | 0.5–1.4 m |
| Support height | 0.33 m | 0.1–1.5 m |

</details>

↑ Top · [All devices](../devices.md)

## Pallet magazine

*Still in development.*

<img src="../img/pmag.webp" width="420" alt="Pallet magazine">

A magazine of empty pallets above a conveyor. It hands them out one by one or collects them on a stack.

### What you can do

- Choose the pallet type, capacity and cycle time.
- Program refilling in the PLC: LOW, EMPTY and FULL report the stock.
- Refill pallets with the button in the panel.

**Simulate fault:** The command ends, ERR turns on, and ERR_ID is 32. Clear the fault and reset it with an edge of RST.

### Signals

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_EN_PMAG1000` | 0.0 | BOOL | 1 = the device may work |
| `Q_HALT_PMAG1000` | 0.1 | BOOL | Brakes to standstill. A new command can take over. 1 = aborts the command |
| `Q_RST_PMAG1000` | 0.2 | BOOL | Edge resets a drive fault |
| `Q_DISP_PMAG1000` | 0.3 | BOOL | Edge: puts an empty pallet on the conveyor |
| `Q_STACK_PMAG1000` | 0.4 | BOOL | Edge: takes an empty pallet or a whole stack of them off the conveyor |
| `Q_OUT_STACK_PMAG1000` | 0.5 | BOOL | Edge: puts the whole stack on the conveyor |
| `Q_ROLL_FWD_PMAG1000` | 0.6 | BOOL | Rollers run forward |
| `Q_ROLL_REV_PMAG1000` | 0.7 | BOOL | Rollers run backward |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_RDY_PMAG1000` | 0.0 | BOOL | 1 = accepts a command |
| `I_BUSY_PMAG1000` | 0.1 | BOOL | 1 = a command is running |
| `I_DONE_PMAG1000` | 0.2 | BOOL | An item has been received. 1 = command done, until its bit is cleared |
| `I_CMD_ABT_PMAG1000` | 0.3 | BOOL | A command was interrupted by another one, or the drive was switched off. 1 = the command was aborted by a signal |
| `I_ERR_PMAG1000` | 0.4 | BOOL | 1 = the command failed |
| `I_OCC_PMAG1000` | 0.5 | BOOL | 1 = the sensor beam is blocked |
| `I_IN_POS_PMAG1000` | 0.6 | BOOL | 1 = the pallet stands in the centre |
| `I_LOW_PMAG1000` | 1.0 | BOOL | 1 = at most two left |
| `I_EMPTY_PMAG1000` | 1.1 | BOOL | The stock has run out |
| `I_FULL_PMAG1000` | 1.2 | BOOL | The magazine is full |
| `I_ERR_ID_PMAG1000` | 2–3 | INT | Number of the error, from the list for S7-1500. Error number of the last command |
| `I_CNT_PMAG1000` | 4–5 | INT | Pallets in the magazine |

### Details

**Commands.** Set the command bit, wait for `DONE` or `ERR`, clear the bit, and wait until `DONE` is gone. HALT aborts the command and sets CMD_ABT.

| ERR_ID | Meaning |
|---|---|
| 1 | not enabled or no power |
| 2 | two commands at once |
| 12 | the stock has run out |
| 13 | the magazine is full |
| 14 | no pallet |
| 17 | towar nie pasuje do palety |
| 18 | the pallet is skewed or off centre |
| 20 | something other than this pallet is on the machine rollers; remove it and give the command again |
| 21 | the pallet is not empty |
| 24 | the stack fits only in an empty magazine; dispense the pallets first |
| 32 | the drive was switched off by its protection or by a fault |

<details>
<summary><b>All settings (11)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Pallet | 1200 × 800 mm | 1200 × 800 mm; 1200 × 1000 mm; 800 × 600 mm |
| Capacity | 15 szt. | 2–20 szt. |
| Initial stock | 10 szt. | 0–20 szt. |
| Cycle time | 8 s | 2–30 s |
| Operation | on PLC commands | on PLC commands; splits a stack into single pallets by itself; stacks pallets by itself |
| Length | 1.5 m | 0.8–6 m |
| Width | 0.9 m | 0.5–2.5 m |
| Transport height | 0.5 m | 0.2–2 m |
| Roller speed | 0.2 m/s | 0.05–1 m/s |
| Drive: Permitted load (0 = no check) | 1500 kg | 0–5000 kg |
| Drive: Safety zone (STO) | – |  |

</details>

↑ Top · [All devices](../devices.md)

## Layer palletizer

<img src="../img/lpal.webp" width="420" alt="Layer palletizer">

A palletizer that stacks goods in full layers. Cartons enter at the top, and a lift brings the pallet under the finished layer.

### What you can do

- Set the infeed height, the infeed belt and the layer pattern.
- Program the cycle: pallet to the centre, LAY_RDY, PUT_LAY for every layer, LOWER and move out.
- Send your own number of items per layer in LAY_QTY.
- Set the *Permitted load* and see what your program does when the drive overheats, or stop the motor with *Block drive*.

**Simulate fault:** The command ends, ERR turns on, and ERR_ID is 32. Clear the fault and reset it with an edge of RST.

### Signals

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_EN_LPAL1000` | 0.0 | BOOL | 1 = the device may work |
| `Q_HALT_LPAL1000` | 0.1 | BOOL | Brakes to standstill. A new command can take over. 1 = aborts the command |
| `Q_RST_LPAL1000` | 0.2 | BOOL | Edge resets a drive fault |
| `Q_PUT_LAY_LPAL1000` | 0.3 | BOOL | Edge: lifts the pallet and puts the finished layer on it |
| `Q_LOWER_LPAL1000` | 0.4 | BOOL | Edge: lowers the pallet onto the conveyor |
| `Q_ROLL_FWD_LPAL1000` | 0.6 | BOOL | Rollers run forward |
| `Q_ROLL_REV_LPAL1000` | 0.7 | BOOL | Rollers run backward |
| `Q_LAY_QTY_LPAL1000` | 2–3 | INT | Items per layer. 0 = full layer |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_RDY_LPAL1000` | 0.0 | BOOL | 1 = accepts a command |
| `I_BUSY_LPAL1000` | 0.1 | BOOL | 1 = a command is running |
| `I_DONE_LPAL1000` | 0.2 | BOOL | An item has been received. 1 = command done, until its bit is cleared |
| `I_CMD_ABT_LPAL1000` | 0.3 | BOOL | A command was interrupted by another one, or the drive was switched off. 1 = the command was aborted by a signal |
| `I_ERR_LPAL1000` | 0.4 | BOOL | 1 = the command failed |
| `I_OCC_LPAL1000` | 0.5 | BOOL | 1 = there is a pallet or goods in the machine |
| `I_IN_POS_LPAL1000` | 0.6 | BOOL | 1 = the pallet stands in the centre |
| `I_LAY_RDY_LPAL1000` | 1.0 | BOOL | The layer is complete and waits for the command |
| `I_PAL_FULL_LPAL1000` | 1.1 | BOOL | 1 = the next layer will not fit |
| `I_LS_DN_LPAL1000` | 1.2 | BOOL | 1 = the lift is down, the rollers may run |
| `I_PE_IN_LPAL1000` | 1.3 | BOOL | Goods at the end of the infeed belt |
| `I_PALLET_LPAL1000` | 1.4 | BOOL | 1 = a pallet is on the rollers |
| `I_ERR_ID_LPAL1000` | 2–3 | INT | Number of the error, from the list for S7-1500. Error number of the last command |
| `I_LAY_CNT_LPAL1000` | 4–5 | INT | Placed in the layer being built |
| `I_PAL_LAY_LPAL1000` | 6–7 | INT | Layers on the pallet |

### Details

**Commands.** Set the command bit, wait for `DONE` or `ERR`, clear the bit, and wait until `DONE` is gone. HALT aborts the command and sets CMD_ABT.

| ERR_ID | Meaning |
|---|---|
| 1 | not enabled or no power |
| 2 | two commands at once |
| 11 | the pallet is full |
| 14 | no pallet |
| 17 | towar nie pasuje do palety |
| 18 | the pallet is skewed or off centre |
| 19 | the pallet is wrapped in film |
| 23 | the layer is not ready |
| 32 | the drive was switched off by its protection or by a fault |

<details>
<summary><b>All settings (13)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Pallet | 1200 × 800 mm | 1200 × 800 mm; 1200 × 1000 mm; 800 × 600 mm |
| Goods enter from the | left | left; right |
| Infeed height | 2.2 m | 1.2–3.5 m |
| Infeed belt length | 1.2 m | 0.6–4 m |
| Infeed belt speed | 0.5 m/s | 0.1–1 m/s |
| Layer pattern | every second one turned | every second one turned; all the same |
| Length | 1.5 m | 0.8–6 m |
| Width | 0.9 m | 0.5–2.5 m |
| Transport height | 0.4 m | 0.2–2 m |
| Roller speed | 0.2 m/s | 0.05–1 m/s |
| Drive: Lifting speed | 0.4 m/s | 0.1–1 m/s |
| Drive: Permitted load (0 = no check) | 1500 kg | 0–5000 kg |
| Drive: Safety zone (STO) | – |  |

</details>

↑ Top · [All devices](../devices.md)

## Pallet wrapper

<img src="../img/wrap.webp" width="420" alt="Pallet wrapper">

A pallet wrapper: turntable, rotary arm, ring or hood machine. A wrapped pallet is one solid load.

### What you can do

- Set the rotation speed, number of turns and film overlap. The cycle time and film use follow from them.
- Stop it halfway and finish from the same position with the same command. A roller command ends the interrupted cycle: the film is cut, and the pallet leaves once the machine is back home.
- Practise running out of film, and fit a new roll with the button in the panel.
- Set the *Permitted load* and see what your program does when the drive overheats, or stop the motor with *Block drive*.

**Simulate fault:** The command ends, ERR turns on, and ERR_ID is 32. Clear the fault and reset it with an edge of RST.

### Signals

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_EN_WRAP1000` | 0.0 | BOOL | 1 = the device may work |
| `Q_HALT_WRAP1000` | 0.1 | BOOL | Brakes to standstill. A new command can take over. 1 = aborts the command |
| `Q_RST_WRAP1000` | 0.2 | BOOL | Edge resets a drive fault |
| `Q_WRAP1000` | 0.3 | BOOL | Edge: wraps the pallet standing in the centre |
| `Q_ROLL_FWD_WRAP1000` | 0.6 | BOOL | Rollers run forward |
| `Q_ROLL_REV_WRAP1000` | 0.7 | BOOL | Rollers run backward |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_RDY_WRAP1000` | 0.0 | BOOL | 1 = accepts a command |
| `I_BUSY_WRAP1000` | 0.1 | BOOL | 1 = a command is running |
| `I_DONE_WRAP1000` | 0.2 | BOOL | An item has been received. 1 = command done, until its bit is cleared |
| `I_CMD_ABT_WRAP1000` | 0.3 | BOOL | A command was interrupted by another one, or the drive was switched off. 1 = the command was aborted by a signal |
| `I_ERR_WRAP1000` | 0.4 | BOOL | 1 = the command failed |
| `I_OCC_WRAP1000` | 0.5 | BOOL | 1 = the sensor beam is blocked |
| `I_IN_POS_WRAP1000` | 0.6 | BOOL | 1 = the pallet stands in the centre |
| `I_FILM_LOW_WRAP1000` | 1.0 | BOOL | The film is running low |
| `I_FILM_EMPTY_WRAP1000` | 1.1 | BOOL | The film has run out |
| `I_ERR_ID_WRAP1000` | 2–3 | INT | Number of the error, from the list for S7-1500. Error number of the last command |
| `I_TURNS_WRAP1000` | 4–5 | INT | Number of turns. In the current or last cycle |
| `I_FILM_LEFT_WRAP1000` | 6–7 | INT | Film on the roll [m] |

### Details

**Commands.** Set the command bit, wait for `DONE` or `ERR`, clear the bit, and wait until `DONE` is gone. HALT aborts the command and sets CMD_ABT.

| ERR_ID | Meaning |
|---|---|
| 1 | not enabled or no power |
| 2 | two commands at once |
| 12 | the stock has run out |
| 14 | no pallet |
| 18 | the pallet is skewed or off centre |
| 20 | something other than this pallet is on the machine rollers; remove it and give the command again |
| 22 | the pallet is too high |
| 32 | the drive was switched off by its protection or by a fault |

<details>
<summary><b>All settings (14)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Type | rotary arm | turntable; rotary arm; ring; hood machine |
| Rotation speed | 20 obr./min | 5–40 obr./min |
| Turns at the bottom | 3 | 1–10 |
| Turns at the top | 2 | 1–10 |
| Film overlap | 50 % | 0–80 % |
| Film on the roll (0 = endless) | 1500 m | 0–5000 m |
| Warn when this much is left | 100 m | 0–1000 m |
| Largest height with the pallet | 2.2 m | 0.8–3 m |
| Length | 1.6 m | 0.8–6 m |
| Width | 0.9 m | 0.5–2.5 m |
| Transport height | 0.5 m | 0.2–2 m |
| Roller speed | 0.2 m/s | 0.05–1 m/s |
| Drive: Permitted load (0 = no check) | 1500 kg | 0–5000 kg |
| Drive: Safety zone (STO) | – |  |

</details>

↑ Top · [All devices](../devices.md)

## Pallet check: weight and contour

*Still in development.*

<img src="../img/pcheck.webp" width="420" alt="Pallet check: weight and contour">

A station that weighs a pallet and checks its height and whether the load sticks out.

### What you can do

- Set the limits for weight, height and overhang.
- Stop the pallet in the centre, wait for MEAS_DONE and route it by PAL_OK or PAL_NOK.
- Receive the weight and height as digits or as DINT and INT numbers.

**Simulate fault:** The rollers stop and FLT turns on. The measurement does not finish.

### Signals

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_RST_PCHK1000` | 0.2 | BOOL | Edge resets a drive fault |
| `Q_ROLL_FWD_PCHK1000` | 0.6 | BOOL | Rollers run forward |
| `Q_ROLL_REV_PCHK1000` | 0.7 | BOOL | Rollers run backward |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_MEAS_DONE_PCHK1000` | 0.0 | BOOL | 1 = the result belongs to the pallet on the scale |
| `I_PAL_OK_PCHK1000` | 0.1 | BOOL | Weight and contour within limits |
| `I_PAL_NOK_PCHK1000` | 0.2 | BOOL | At least one limit exceeded |
| `I_FLT_PCHK1000` | 0.4 | BOOL | Fault: the drive is switched off. Roller drive switched off |
| `I_OCC_PCHK1000` | 0.5 | BOOL | 1 = the sensor beam is blocked |
| `I_IN_POS_PCHK1000` | 0.6 | BOOL | 1 = the pallet stands in the centre |
| `I_OVERWT_PCHK1000` | 1.0 | BOOL | Pallet too heavy |
| `I_OVERHGT_PCHK1000` | 1.1 | BOOL | Pallet too high |
| `I_OVHG_F_PCHK1000` | 1.2 | BOOL | The load sticks out at the front |
| `I_OVHG_B_PCHK1000` | 1.3 | BOOL | The load sticks out at the back |
| `I_OVHG_L_PCHK1000` | 1.4 | BOOL | The load sticks out on the left |
| `I_OVHG_R_PCHK1000` | 1.5 | BOOL | The load sticks out on the right |
| `I_CNT_PCHK1000` | 3 | BYTE | +1 after every measurement, returns to 0 after 255 |
| `I_WT_PCHK1000` | 4–7 | DINT | Weight of the pallet with its load [g]. Only with *Result for the PLC*: number (INT or DINT) |
| `I_HGT_PCHK1000` | 8–9 | INT | Height of the pallet with its load [mm], including the pallet. Only with *Result for the PLC*: number (INT or DINT) |
| `I_WT_SIGN_PCHK1000` | 10 | CHAR | Sign of the weight. + or −. Only with *Result for the PLC*: digits: 1 byte = 1 character |
| `I_WT_PCHK1000` | 11–17 | CHAR[7] | Weight of the pallet with its load. Weight digits [g], highest first, with leading zeros. Only with *Result for the PLC*: digits: 1 byte = 1 character |
| `I_HGT_PCHK1000` | 18–21 | CHAR[4] | Height of the pallet with its load. Digits [mm] including the pallet, highest first, with leading zeros. Only with *Result for the PLC*: digits: 1 byte = 1 character |

<details>
<summary><b>All settings (11)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Largest weight | 1000 kg | 10–3000 kg |
| Largest height with the pallet | 1.8 m | 0.3–3 m |
| The load may stick out by | 20 mm | 0–200 mm |
| Measuring time | 1000 ms | 100–5000 ms |
| Result for the PLC | digits: 1 byte = 1 character | digits: 1 byte = 1 character; number (INT or DINT) |
| Length | 1.6 m | 0.8–6 m |
| Width | 0.9 m | 0.5–2.5 m |
| Transport height | 0.5 m | 0.2–2 m |
| Roller speed | 0.2 m/s | 0.05–1 m/s |
| Drive: Permitted load (0 = no check) | 3000 kg | 0–5000 kg |
| Drive: Safety zone (STO) | – |  |

</details>

↑ Top · [All devices](../devices.md)
