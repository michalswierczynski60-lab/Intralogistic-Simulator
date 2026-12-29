# Sorting

[← All devices](../devices.md)

- [Angled spur / merge](#angled-spur--merge)
- [SWD – swivel wheel sorter](#swd--swivel-wheel-sorter)
- [SWD in a conveyor](#swd-in-a-conveyor)
- [90° transfer](#90-transfer)
- [90° transfer in a conveyor](#90-transfer-in-a-conveyor)
- [Turntable](#turntable)
- [Pusher](#pusher)
- [Stopper](#stopper)

## Angled spur / merge

| at the infeed (divert) | at the outfeed (merge) |
|---|---|
| <img src="../img/spur-in.webp" width="260" alt="at the infeed (divert)"> | <img src="../img/spur-out.webp" width="260" alt="at the outfeed (merge)"> |

A short conveyor with an angled edge that joins a side lane to the main line, usually behind a wheel sorter.

### What you can do

- Point at the side of a straight conveyor: it snaps there at 30°, 45° or 60°, as an infeed or an outfeed, and the side guide opens.
- It stays joined when you change its angle or length.
- Alignment rollers turn goods with the long side along the lane.
- Choose one of the drives below. The program assigns the matching signals and address size. A basic inverter has a few settings, an advanced one also has speed limits, an S-curve, a current limit, a brake and automatic fault reset.
- Set the *Permitted load* and see what your program does when the drive overheats, or stop the motor with *Block drive*.
- With a geared motor, choose the *Motor power*. The panel shows the recommended power for the load, the highest load for the chosen motor and the whole calculation.

**Simulate fault:** The drive stops and reports a fault in its own way, for example by a bit, a state or a fault code.

### Signals

#### Signals of the drive

The default is *Motor roller controller (speed, fault, current)*. Open another one to see its signals.

<details open>
<summary><b>Motor roller controller (speed, fault, current)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_RUN_CONV1000` | 0.0 | BOOL | Runs the drive forward as long as the bit is 1. Only with *Control from the PLC*: start and direction, always 100% or start, direction, FAST/SLOW |
| `Q_DIR_REV_CONV1000` | 0.1 | BOOL | 1 = runs backwards. Only with *Control from the PLC*: start and direction, always 100% or start, direction, FAST/SLOW |
| `Q_FAST_CONV1000` | 0.2 | BOOL | Selects the speed. 0 = SLOW speed, 1 = FAST speed. Only with *Control from the PLC*: start, direction, FAST/SLOW |
| `Q_SPD_SP_CONV1000` | 1 | SINT | Speed setpoint. −100…100%, 0 = stop. Only with *Control from the PLC*: speed in percent (SINT) |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_MTR_FLT_CONV1000` | 2.0 | BOOL | Motor fault. Motor error 1 |
| `I_CURR_ACT_CONV1000` | 8–9 | INT | Motor current [mA] |

</details>

<details>
<summary><b>Basic inverter (start, speed, status)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_RUN_CONV1000` | 0.0 | BOOL | Runs the drive forward as long as the bit is 1 |
| `Q_REV_CONV1000` | 0.1 | BOOL | Runs in reverse. Both directions at once mean stop. Only with *Reversing operation* |
| `Q_RST_CONV1000` | 0.2 | BOOL | Edge resets the fault |
| `Q_SPD_SP_CONV1000` | 2–3 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_RDY_CONV1000` | 0.0 | BOOL | Ready: powered and without a fault |
| `I_RUN_FB_CONV1000` | 0.1 | BOOL | Running feedback. The drive is turning |
| `I_FLT_CONV1000` | 0.2 | BOOL | Fault: the drive is switched off |
| `I_AT_SPD_CONV1000` | 0.3 | BOOL | The set speed has been reached |
| `I_SPD_ACT_CONV1000` | 2–3 | INT | Actual speed. 16384 = 100% |

</details>

<details>
<summary><b>Basic inverter, terminal control (BOOL)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_FWD_CONV1000` | 0.0 | BOOL | Runs forward as long as the bit is 1 |
| `Q_REV_CONV1000` | 0.1 | BOOL | Runs in reverse. Both directions at once mean stop. Only with *Reversing operation* |
| `Q_RST_CONV1000` | 0.2 | BOOL | Edge resets the fault |
| `Q_FAST_CONV1000` | 0.3 | BOOL | Selects the speed. 0 = slow speed, 1 = 100%. Only with *Control from the PLC*: start, FAST/SLOW |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_RDY_CONV1000` | 0.0 | BOOL | Ready: powered and without a fault |
| `I_FLT_CONV1000` | 0.2 | BOOL | Fault: the drive is switched off |

</details>

<details>
<summary><b>Advanced inverter (start, speed, status)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_RUN_CONV1000` | 0.0 | BOOL | Runs the drive forward as long as the bit is 1 |
| `Q_REV_CONV1000` | 0.1 | BOOL | Runs in reverse. Both directions at once mean stop. Only with *Reversing operation* |
| `Q_RST_CONV1000` | 0.2 | BOOL | Edge resets the fault |
| `Q_SPD_SP_CONV1000` | 2–3 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_RDY_CONV1000` | 0.0 | BOOL | Ready: powered and without a fault |
| `I_RUN_FB_CONV1000` | 0.1 | BOOL | Running feedback. The drive is turning |
| `I_FLT_CONV1000` | 0.2 | BOOL | Fault: the drive is switched off |
| `I_AT_SPD_CONV1000` | 0.3 | BOOL | The set speed has been reached |
| `I_WARN_CONV1000` | 0.4 | BOOL | 1 = the motor is overheating, but the drive still runs |
| `I_SPD_ACT_CONV1000` | 2–3 | INT | Actual speed. 16384 = 100% |

</details>

<details>
<summary><b>Advanced inverter, drive profile bits (telegram 1)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_STW1_CONV1000` | 0–1 | WORD | Control word: 16#047E, then 16#047F. Only with *Control bits in the PLC*: one word (WORD) |
| `Q_PLC_CTRL_CONV1000` | 0.2 | BOOL | Bit 10. 1 = the drive follows the PLC. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_DIR_REV_CONV1000` | 0.3 | BOOL | Bit 11. 1 = runs backwards. Only with *Reversing operation* |
| `Q_ON_CONV1000` | 1.0 | BOOL | Bit 0. 1 = switches the drive on, 0 = brakes and switches it off. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_COAST_CONV1000` | 1.1 | BOOL | Bit 1. 0 = cuts off the motor at once. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_QSTOP_CONV1000` | 1.2 | BOOL | Bit 2. 0 = fastest braking. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_OP_EN_CONV1000` | 1.3 | BOOL | Bit 3. 1 = the motor may turn. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RAMP_EN_CONV1000` | 1.4 | BOOL | Bit 4. 0 = the speed drops to zero at once, without a ramp. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RAMP_RUN_CONV1000` | 1.5 | BOOL | Bit 5. 0 = the speed stays as it is now. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_SP_EN_CONV1000` | 1.6 | BOOL | Bit 6. 0 = the setpoint counts as zero and the drive slows down on the ramp. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RST_CONV1000` | 1.7 | BOOL | Bit 7. A change from 0 to 1 resets the fault. Only with *Control bits in the PLC*: separate named signals |
| `Q_SPD_SP_CONV1000` | 2–3 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_SPD_OK_CONV1000` | 0.0 | BOOL | Bit 8. 1 = the speed is within 10% of the setpoint. Only with *Control bits in the PLC*: separate named signals |
| `I_ZSW1_CONV1000` | 0–1 | WORD | Bit 3 fault, bit 7 warning. Only with *Control bits in the PLC*: one word (WORD) |
| `I_CTRL_REQ_CONV1000` | 0.1 | BOOL | Bit 9. 1 = the drive expects control from the PLC. Only with *Control bits in the PLC*: separate named signals |
| `I_AT_SPD_CONV1000` | 0.2 | BOOL | Bit 10. 1 = the set speed has been reached. Only with *Control bits in the PLC*: separate named signals |
| `I_CURR_OK_CONV1000` | 0.3 | BOOL | Bit 11. 0 = the drive has reached its current limit. Only with *Control bits in the PLC*: separate named signals |
| `I_MTR_OK_CONV1000` | 0.5 | BOOL | Bit 13. 0 = the motor is too hot. Only with *Control bits in the PLC*: separate named signals |
| `I_FWD_FB_CONV1000` | 0.6 | BOOL | Bit 14. 1 = running forwards or stopped. Only with *Control bits in the PLC*: separate named signals |
| `I_INV_OK_CONV1000` | 0.7 | BOOL | Bit 15. 1 = the inverter is not overloaded. Always 1 in the simulation. Only with *Control bits in the PLC*: separate named signals |
| `I_RDY_ON_CONV1000` | 1.0 | BOOL | Bit 0. 1 = can be switched on: powered, no fault and not inhibited. Only with *Control bits in the PLC*: separate named signals |
| `I_ON_STS_CONV1000` | 1.1 | BOOL | Bit 1. 1 = switched on by bit 0. Only with *Control bits in the PLC*: separate named signals |
| `I_RUN_FB_CONV1000` | 1.2 | BOOL | Bit 2. 1 = the drive runs and follows the speed setpoint. Only with *Control bits in the PLC*: separate named signals |
| `I_FLT_CONV1000` | 1.3 | BOOL | Bit 3. 1 = fault, the drive stands still. Control bit 7 resets it. Only with *Control bits in the PLC*: separate named signals |
| `I_NO_COAST_CONV1000` | 1.4 | BOOL | Bit 4. 0 = the motor is cut off by control bit 1. Only with *Control bits in the PLC*: separate named signals |
| `I_NO_QSTOP_CONV1000` | 1.5 | BOOL | Bit 5. 0 = the quick stop from control bit 2 is active. Only with *Control bits in the PLC*: separate named signals |
| `I_ON_INH_CONV1000` | 1.6 | BOOL | Bit 6. 1 = cannot be switched on until control bit 0 returns to 0. Only with *Control bits in the PLC*: separate named signals |
| `I_WARN_CONV1000` | 1.7 | BOOL | Bit 7. 1 = the motor is overheating, but the drive still runs. Only with *Control bits in the PLC*: separate named signals |
| `I_SPD_ACT_CONV1000` | 2–3 | INT | Actual speed. 16384 = 100% |

</details>

<details>
<summary><b>Advanced inverter, profile bits and motor current</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_STW_CONV1000` | 0–1 | WORD | Control word: 16#047E, then 16#047F. Only with *Control bits in the PLC*: one word (WORD) |
| `Q_PLC_CTRL_CONV1000` | 0.2 | BOOL | Bit 10. 1 = the drive follows the PLC. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_DIR_REV_CONV1000` | 0.4 | BOOL | Bit 12. 1 = runs backwards. Only with *Reversing operation* |
| `Q_ON_CONV1000` | 1.0 | BOOL | Bit 0. 1 = switches the drive on, 0 = brakes and switches it off. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_COAST_CONV1000` | 1.1 | BOOL | Bit 1. 0 = cuts off the motor at once. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_QSTOP_CONV1000` | 1.2 | BOOL | Bit 2. 0 = fastest braking. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_OP_EN_CONV1000` | 1.3 | BOOL | Bit 3. 1 = the motor may turn. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RAMP_EN_CONV1000` | 1.4 | BOOL | Bit 4. 0 = the speed drops to zero at once, without a ramp. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RAMP_RUN_CONV1000` | 1.5 | BOOL | Bit 5. 0 = the speed stays as it is now. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_SP_EN_CONV1000` | 1.6 | BOOL | Bit 6. 0 = the setpoint counts as zero and the drive slows down on the ramp. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RST_CONV1000` | 1.7 | BOOL | Bit 7. A change from 0 to 1 resets the fault. Only with *Control bits in the PLC*: separate named signals |
| `Q_SPD_SP_CONV1000` | 2–3 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_AT_SPD_CONV1000` | 0.0 | BOOL | Bit 8. 1 = the set speed has been reached. Only with *Control bits in the PLC*: separate named signals |
| `I_ZSW_CONV1000` | 0–1 | WORD | Bit 3 fault, bit 7 warning, bit 8 speed reached. Only with *Control bits in the PLC*: one word (WORD) |
| `I_CTRL_REQ_CONV1000` | 0.1 | BOOL | Bit 9. 1 = the drive expects control from the PLC. Only with *Control bits in the PLC*: separate named signals |
| `I_FWD_FB_CONV1000` | 0.3 | BOOL | Bit 11. 1 = running forwards. Only with *Control bits in the PLC*: separate named signals |
| `I_REV_FB_CONV1000` | 0.4 | BOOL | Bit 12. 1 = running backwards. Only with *Control bits in the PLC*: separate named signals |
| `I_RDY_ON_CONV1000` | 1.0 | BOOL | Bit 0. 1 = can be switched on: powered, no fault and not inhibited. Only with *Control bits in the PLC*: separate named signals |
| `I_ON_STS_CONV1000` | 1.1 | BOOL | Bit 1. 1 = switched on by bit 0. Only with *Control bits in the PLC*: separate named signals |
| `I_RUN_FB_CONV1000` | 1.2 | BOOL | Bit 2. 1 = the drive runs and follows the speed setpoint. Only with *Control bits in the PLC*: separate named signals |
| `I_FLT_CONV1000` | 1.3 | BOOL | Bit 3. 1 = fault, the drive stands still. Control bit 7 resets it. Only with *Control bits in the PLC*: separate named signals |
| `I_NO_COAST_CONV1000` | 1.4 | BOOL | Bit 4. 0 = the motor is cut off by control bit 1. Only with *Control bits in the PLC*: separate named signals |
| `I_NO_QSTOP_CONV1000` | 1.5 | BOOL | Bit 5. 0 = the quick stop from control bit 2 is active. Only with *Control bits in the PLC*: separate named signals |
| `I_ON_INH_CONV1000` | 1.6 | BOOL | Bit 6. 1 = cannot be switched on until control bit 0 returns to 0. Only with *Control bits in the PLC*: separate named signals |
| `I_WARN_CONV1000` | 1.7 | BOOL | Bit 7. 1 = the motor is overheating, but the drive still runs. Only with *Control bits in the PLC*: separate named signals |
| `I_SPD_ACT_CONV1000` | 2–3 | INT | Actual speed. 16384 = 100% |
| `I_CURR_ACT_CONV1000` | 4–5 | INT | Motor current [0,1% In] |

</details>

<details>
<summary><b>Advanced inverter, simple bits and ramp from the PLC</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_PO1_CONV1000` | 0–1 | WORD | Control: 16#0006 = run, 16#0040 = reset. Only with *Control bits in the PLC*: one word (WORD) |
| `Q_INHIBIT_CONV1000` | 1.0 | BOOL | Bit 0. 1 = the drive is inhibited. Set 0 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_QSTOP_CONV1000` | 1.1 | BOOL | Bit 1. 0 = fastest braking. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RUN_CONV1000` | 1.2 | BOOL | Bit 2. 1 = runs at the set speed, 0 = brakes on the ramp. Only with *Control bits in the PLC*: separate named signals |
| `Q_RST_CONV1000` | 1.6 | BOOL | Bit 6. A change from 0 to 1 resets the fault. Only with *Control bits in the PLC*: separate named signals |
| `Q_SPD_SP_CONV1000` | 2–3 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |
| `Q_RAMP_T_CONV1000` | 4–5 | INT | Ramp [ms], 0 = from the parameter |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_STATE_CONV1000` | 0 | BYTE | 2 stopped, 4 running; with a fault 84 overload, 8 motor blocked. Only with *Control bits in the PLC*: separate named signals |
| `I_PI1_CONV1000` | 0–1 | WORD | Bit 5 fault, bits 8–15 state or fault code. Only with *Control bits in the PLC*: one word (WORD) |
| `I_RUN_FB_CONV1000` | 1.0 | BOOL | Bit 0. 1 = the drive runs and follows the speed setpoint. Only with *Control bits in the PLC*: separate named signals |
| `I_RDY_CONV1000` | 1.1 | BOOL | Bit 1. 1 = powered and without a fault. Only with *Control bits in the PLC*: separate named signals |
| `I_PD_OK_CONV1000` | 1.2 | BOOL | Bit 2. 1 = the drive accepts data from the PLC. Only with *Control bits in the PLC*: separate named signals |
| `I_FLT_CONV1000` | 1.5 | BOOL | Bit 5. 1 = fault, the drive stands still. Control bit 6 resets it. Only with *Control bits in the PLC*: separate named signals |
| `I_CURR_ACT_CONV1000` | 2–3 | INT | Motor current [0,1% In] |
| `I_PI3_CONV1000` | 4–5 | WORD | Reserved, always 0. Only with *Control bits in the PLC*: one word (WORD) |

</details>

<details>
<summary><b>Soft starter (BOOL, also AS-i)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_FWD_CONV1000` | 0.0 | BOOL | Runs forward as long as the bit is 1 |
| `Q_REV_CONV1000` | 0.1 | BOOL | Runs in reverse. Both directions at once mean stop. Only with *Reversing operation* |
| `Q_RST_CONV1000` | 0.2 | BOOL | Edge resets the fault |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_STATE_0_CONV1000` | 0.0 | BOOL | State_1/State_0: 00 fault, 01 ready |
| `I_STATE_1_CONV1000` | 0.1 | BOOL | 10 running with warning, 11 running |

</details>

<details>
<summary><b>Contactor / direct on line (BOOL)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_RUN_CONV1000` | 0.0 | BOOL | Runs the drive forward as long as the bit is 1 |
| `Q_REV_CONV1000` | 0.1 | BOOL | Runs in reverse. Both directions at once mean stop. Only with *Reversing operation* |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_MS_OK_CONV1000` | 0.0 | BOOL | Drops to 0 after an overload. Motor circuit breaker on |

</details>

<details>
<summary><b>All settings (32)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Length | 1.6 m | 0.3–30 m |
| Width | 0.6 m | 0.2–2.5 m |
| Transport height | 0.8 m | 0.1–6 m |
| Angle | 45° | 30°; 45°; 60° |
| Side of the main line | branch to the right | branch to the right; branch to the left |
| Angled edge | at the infeed (divert) | at the infeed (divert); at the outfeed (merge) |
| Alignment rollers | on | on, off |
| Speed 100% | 0.6 m/s | 0.05–3 m/s |
| Drive: Ramp 0–100% | 0.4 s | 0–10 s |
| Drive | Motor roller controller (speed, fault, current) | Motor roller controller (speed, fault, current); Basic inverter (start, speed, status); Basic inverter, terminal control (BOOL); Advanced inverter (start, speed, status); Advanced inverter, drive profile bits (telegram 1); Advanced inverter, profile bits and motor current; Advanced inverter, simple bits and ramp from the PLC; Soft starter (BOOL, also AS-i); Contactor / direct on line (BOOL); Always on (no I/O) |
| Drive: Control bits in the PLC | separate named signals | separate named signals; one word (WORD) |
| Drive: Control from the PLC | start and direction, always 100% | start and direction, always 100%; start, direction, FAST/SLOW; speed in percent (SINT) |
| Drive: Control from the PLC | start, always 100% | start, always 100%; start, FAST/SLOW |
| Drive: Motor power | match to the load | match to the load; 0,12 kW; 0,18 kW; 0,25 kW; 0,37 kW; 0,55 kW; 0,75 kW; 1,1 kW; 1,5 kW; 2,2 kW; 3 kW; 4 kW |
| Drive: Permitted load (0 = no check) | 100 kg | 0–5000 kg |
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
| Side guides | Auto (open at junctions) | Auto (open at junctions); Left only; Right only; None |
| Support legs | on | on, off |
| Leg bracing | Automatic, by height | Automatic, by height; None; H frame; Truss |

</details>

↑ Top · [All devices](../devices.md)

## SWD – swivel wheel sorter

<img src="../img/swd.webp" width="420" alt="SWD – swivel wheel sorter">

Rows of driven wheels that turn and send goods left, right or straight on without stopping.

### What you can do

- Choose the angle and the directions; unused direction signals disappear.
- Set the switching time and interlock the turn: wheels must not turn under a carton.
- Choose one of the drives below. The program assigns the matching signals and address size. A basic inverter has a few settings, an advanced one also has speed limits, an S-curve, a current limit, a brake and automatic fault reset.
- Set the *Permitted load* and see what your program does when the drive overheats, or stop the motor with *Block drive*.
- With a geared motor, choose the *Motor power*. The panel shows the recommended power for the load, the highest load for the chosen motor and the whole calculation.

**Simulate fault:** The drive stops and reports a fault in its own way, for example by a bit, a state or a fault code.

### Signals

#### Signals of the device

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_DIV_L_SORT1000` | 0.0 | BOOL | Turns the wheels to the left. Neither bit, or both, means straight on. Only with *Directions*: left and right or left |
| `Q_DIV_R_SORT1000` | 0.1 | BOOL | Turns the wheels to the right. Only with *Directions*: left and right or right |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_POS_STR_SORT1000` | 0.0 | BOOL | Wheels point straight on |
| `I_POS_L_SORT1000` | 0.1 | BOOL | Wheels fully turned to the left. Only with *Directions*: left and right or left |
| `I_POS_R_SORT1000` | 0.2 | BOOL | Wheels fully turned to the right. Only with *Directions*: left and right or right |

#### Signals of the drive

The default is *Basic inverter, terminal control (BOOL)*. Open another one to see its signals.

<details open>
<summary><b>Basic inverter, terminal control (BOOL)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_FWD_SORT1000` | 2.0 | BOOL | Runs forward as long as the bit is 1 |
| `Q_REV_SORT1000` | 2.1 | BOOL | Runs in reverse. Both directions at once mean stop. Only with *Reversing operation* |
| `Q_RST_SORT1000` | 2.2 | BOOL | Edge resets the fault |
| `Q_FAST_SORT1000` | 2.3 | BOOL | Selects the speed. 0 = slow speed, 1 = 100%. Only with *Control from the PLC*: start, FAST/SLOW |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_RDY_SORT1000` | 2.0 | BOOL | Ready: powered and without a fault |
| `I_FLT_SORT1000` | 2.2 | BOOL | Fault: the drive is switched off |

</details>

<details>
<summary><b>Basic inverter (start, speed, status)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_RUN_SORT1000` | 2.0 | BOOL | Runs the drive forward as long as the bit is 1 |
| `Q_REV_SORT1000` | 2.1 | BOOL | Runs in reverse. Both directions at once mean stop. Only with *Reversing operation* |
| `Q_RST_SORT1000` | 2.2 | BOOL | Edge resets the fault |
| `Q_SPD_SP_SORT1000` | 4–5 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_RDY_SORT1000` | 2.0 | BOOL | Ready: powered and without a fault |
| `I_RUN_FB_SORT1000` | 2.1 | BOOL | Running feedback. The drive is turning |
| `I_FLT_SORT1000` | 2.2 | BOOL | Fault: the drive is switched off |
| `I_AT_SPD_SORT1000` | 2.3 | BOOL | The set speed has been reached |
| `I_SPD_ACT_SORT1000` | 4–5 | INT | Actual speed. 16384 = 100% |

</details>

<details>
<summary><b>Advanced inverter (start, speed, status)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_RUN_SORT1000` | 2.0 | BOOL | Runs the drive forward as long as the bit is 1 |
| `Q_REV_SORT1000` | 2.1 | BOOL | Runs in reverse. Both directions at once mean stop. Only with *Reversing operation* |
| `Q_RST_SORT1000` | 2.2 | BOOL | Edge resets the fault |
| `Q_SPD_SP_SORT1000` | 4–5 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_RDY_SORT1000` | 2.0 | BOOL | Ready: powered and without a fault |
| `I_RUN_FB_SORT1000` | 2.1 | BOOL | Running feedback. The drive is turning |
| `I_FLT_SORT1000` | 2.2 | BOOL | Fault: the drive is switched off |
| `I_AT_SPD_SORT1000` | 2.3 | BOOL | The set speed has been reached |
| `I_WARN_SORT1000` | 2.4 | BOOL | 1 = the motor is overheating, but the drive still runs |
| `I_SPD_ACT_SORT1000` | 4–5 | INT | Actual speed. 16384 = 100% |

</details>

<details>
<summary><b>Advanced inverter, drive profile bits (telegram 1)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_STW1_SORT1000` | 2–3 | WORD | Control word: 16#047E, then 16#047F. Only with *Control bits in the PLC*: one word (WORD) |
| `Q_PLC_CTRL_SORT1000` | 2.2 | BOOL | Bit 10. 1 = the drive follows the PLC. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_DIR_REV_SORT1000` | 2.3 | BOOL | Bit 11. 1 = runs backwards. Only with *Reversing operation* |
| `Q_ON_SORT1000` | 3.0 | BOOL | Bit 0. 1 = switches the drive on, 0 = brakes and switches it off. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_COAST_SORT1000` | 3.1 | BOOL | Bit 1. 0 = cuts off the motor at once. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_QSTOP_SORT1000` | 3.2 | BOOL | Bit 2. 0 = fastest braking. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_OP_EN_SORT1000` | 3.3 | BOOL | Bit 3. 1 = the motor may turn. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RAMP_EN_SORT1000` | 3.4 | BOOL | Bit 4. 0 = the speed drops to zero at once, without a ramp. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RAMP_RUN_SORT1000` | 3.5 | BOOL | Bit 5. 0 = the speed stays as it is now. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_SP_EN_SORT1000` | 3.6 | BOOL | Bit 6. 0 = the setpoint counts as zero and the drive slows down on the ramp. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RST_SORT1000` | 3.7 | BOOL | Bit 7. A change from 0 to 1 resets the fault. Only with *Control bits in the PLC*: separate named signals |
| `Q_SPD_SP_SORT1000` | 4–5 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_SPD_OK_SORT1000` | 2.0 | BOOL | Bit 8. 1 = the speed is within 10% of the setpoint. Only with *Control bits in the PLC*: separate named signals |
| `I_ZSW1_SORT1000` | 2–3 | WORD | Bit 3 fault, bit 7 warning. Only with *Control bits in the PLC*: one word (WORD) |
| `I_CTRL_REQ_SORT1000` | 2.1 | BOOL | Bit 9. 1 = the drive expects control from the PLC. Only with *Control bits in the PLC*: separate named signals |
| `I_AT_SPD_SORT1000` | 2.2 | BOOL | Bit 10. 1 = the set speed has been reached. Only with *Control bits in the PLC*: separate named signals |
| `I_CURR_OK_SORT1000` | 2.3 | BOOL | Bit 11. 0 = the drive has reached its current limit. Only with *Control bits in the PLC*: separate named signals |
| `I_MTR_OK_SORT1000` | 2.5 | BOOL | Bit 13. 0 = the motor is too hot. Only with *Control bits in the PLC*: separate named signals |
| `I_FWD_FB_SORT1000` | 2.6 | BOOL | Bit 14. 1 = running forwards or stopped. Only with *Control bits in the PLC*: separate named signals |
| `I_INV_OK_SORT1000` | 2.7 | BOOL | Bit 15. 1 = the inverter is not overloaded. Always 1 in the simulation. Only with *Control bits in the PLC*: separate named signals |
| `I_RDY_ON_SORT1000` | 3.0 | BOOL | Bit 0. 1 = can be switched on: powered, no fault and not inhibited. Only with *Control bits in the PLC*: separate named signals |
| `I_ON_STS_SORT1000` | 3.1 | BOOL | Bit 1. 1 = switched on by bit 0. Only with *Control bits in the PLC*: separate named signals |
| `I_RUN_FB_SORT1000` | 3.2 | BOOL | Bit 2. 1 = the drive runs and follows the speed setpoint. Only with *Control bits in the PLC*: separate named signals |
| `I_FLT_SORT1000` | 3.3 | BOOL | Bit 3. 1 = fault, the drive stands still. Control bit 7 resets it. Only with *Control bits in the PLC*: separate named signals |
| `I_NO_COAST_SORT1000` | 3.4 | BOOL | Bit 4. 0 = the motor is cut off by control bit 1. Only with *Control bits in the PLC*: separate named signals |
| `I_NO_QSTOP_SORT1000` | 3.5 | BOOL | Bit 5. 0 = the quick stop from control bit 2 is active. Only with *Control bits in the PLC*: separate named signals |
| `I_ON_INH_SORT1000` | 3.6 | BOOL | Bit 6. 1 = cannot be switched on until control bit 0 returns to 0. Only with *Control bits in the PLC*: separate named signals |
| `I_WARN_SORT1000` | 3.7 | BOOL | Bit 7. 1 = the motor is overheating, but the drive still runs. Only with *Control bits in the PLC*: separate named signals |
| `I_SPD_ACT_SORT1000` | 4–5 | INT | Actual speed. 16384 = 100% |

</details>

<details>
<summary><b>Advanced inverter, profile bits and motor current</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_STW_SORT1000` | 2–3 | WORD | Control word: 16#047E, then 16#047F. Only with *Control bits in the PLC*: one word (WORD) |
| `Q_PLC_CTRL_SORT1000` | 2.2 | BOOL | Bit 10. 1 = the drive follows the PLC. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_DIR_REV_SORT1000` | 2.4 | BOOL | Bit 12. 1 = runs backwards. Only with *Reversing operation* |
| `Q_ON_SORT1000` | 3.0 | BOOL | Bit 0. 1 = switches the drive on, 0 = brakes and switches it off. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_COAST_SORT1000` | 3.1 | BOOL | Bit 1. 0 = cuts off the motor at once. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_QSTOP_SORT1000` | 3.2 | BOOL | Bit 2. 0 = fastest braking. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_OP_EN_SORT1000` | 3.3 | BOOL | Bit 3. 1 = the motor may turn. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RAMP_EN_SORT1000` | 3.4 | BOOL | Bit 4. 0 = the speed drops to zero at once, without a ramp. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RAMP_RUN_SORT1000` | 3.5 | BOOL | Bit 5. 0 = the speed stays as it is now. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_SP_EN_SORT1000` | 3.6 | BOOL | Bit 6. 0 = the setpoint counts as zero and the drive slows down on the ramp. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RST_SORT1000` | 3.7 | BOOL | Bit 7. A change from 0 to 1 resets the fault. Only with *Control bits in the PLC*: separate named signals |
| `Q_SPD_SP_SORT1000` | 4–5 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_AT_SPD_SORT1000` | 2.0 | BOOL | Bit 8. 1 = the set speed has been reached. Only with *Control bits in the PLC*: separate named signals |
| `I_ZSW_SORT1000` | 2–3 | WORD | Bit 3 fault, bit 7 warning, bit 8 speed reached. Only with *Control bits in the PLC*: one word (WORD) |
| `I_CTRL_REQ_SORT1000` | 2.1 | BOOL | Bit 9. 1 = the drive expects control from the PLC. Only with *Control bits in the PLC*: separate named signals |
| `I_FWD_FB_SORT1000` | 2.3 | BOOL | Bit 11. 1 = running forwards. Only with *Control bits in the PLC*: separate named signals |
| `I_REV_FB_SORT1000` | 2.4 | BOOL | Bit 12. 1 = running backwards. Only with *Control bits in the PLC*: separate named signals |
| `I_RDY_ON_SORT1000` | 3.0 | BOOL | Bit 0. 1 = can be switched on: powered, no fault and not inhibited. Only with *Control bits in the PLC*: separate named signals |
| `I_ON_STS_SORT1000` | 3.1 | BOOL | Bit 1. 1 = switched on by bit 0. Only with *Control bits in the PLC*: separate named signals |
| `I_RUN_FB_SORT1000` | 3.2 | BOOL | Bit 2. 1 = the drive runs and follows the speed setpoint. Only with *Control bits in the PLC*: separate named signals |
| `I_FLT_SORT1000` | 3.3 | BOOL | Bit 3. 1 = fault, the drive stands still. Control bit 7 resets it. Only with *Control bits in the PLC*: separate named signals |
| `I_NO_COAST_SORT1000` | 3.4 | BOOL | Bit 4. 0 = the motor is cut off by control bit 1. Only with *Control bits in the PLC*: separate named signals |
| `I_NO_QSTOP_SORT1000` | 3.5 | BOOL | Bit 5. 0 = the quick stop from control bit 2 is active. Only with *Control bits in the PLC*: separate named signals |
| `I_ON_INH_SORT1000` | 3.6 | BOOL | Bit 6. 1 = cannot be switched on until control bit 0 returns to 0. Only with *Control bits in the PLC*: separate named signals |
| `I_WARN_SORT1000` | 3.7 | BOOL | Bit 7. 1 = the motor is overheating, but the drive still runs. Only with *Control bits in the PLC*: separate named signals |
| `I_SPD_ACT_SORT1000` | 4–5 | INT | Actual speed. 16384 = 100% |
| `I_CURR_ACT_SORT1000` | 6–7 | INT | Motor current [0,1% In] |

</details>

<details>
<summary><b>Advanced inverter, simple bits and ramp from the PLC</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_PO1_SORT1000` | 2–3 | WORD | Control: 16#0006 = run, 16#0040 = reset. Only with *Control bits in the PLC*: one word (WORD) |
| `Q_INHIBIT_SORT1000` | 3.0 | BOOL | Bit 0. 1 = the drive is inhibited. Set 0 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_QSTOP_SORT1000` | 3.1 | BOOL | Bit 1. 0 = fastest braking. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RUN_SORT1000` | 3.2 | BOOL | Bit 2. 1 = runs at the set speed, 0 = brakes on the ramp. Only with *Control bits in the PLC*: separate named signals |
| `Q_RST_SORT1000` | 3.6 | BOOL | Bit 6. A change from 0 to 1 resets the fault. Only with *Control bits in the PLC*: separate named signals |
| `Q_SPD_SP_SORT1000` | 4–5 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |
| `Q_RAMP_T_SORT1000` | 6–7 | INT | Ramp [ms], 0 = from the parameter |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_STATE_SORT1000` | 2 | BYTE | 2 stopped, 4 running; with a fault 84 overload, 8 motor blocked. Only with *Control bits in the PLC*: separate named signals |
| `I_PI1_SORT1000` | 2–3 | WORD | Bit 5 fault, bits 8–15 state or fault code. Only with *Control bits in the PLC*: one word (WORD) |
| `I_RUN_FB_SORT1000` | 3.0 | BOOL | Bit 0. 1 = the drive runs and follows the speed setpoint. Only with *Control bits in the PLC*: separate named signals |
| `I_RDY_SORT1000` | 3.1 | BOOL | Bit 1. 1 = powered and without a fault. Only with *Control bits in the PLC*: separate named signals |
| `I_PD_OK_SORT1000` | 3.2 | BOOL | Bit 2. 1 = the drive accepts data from the PLC. Only with *Control bits in the PLC*: separate named signals |
| `I_FLT_SORT1000` | 3.5 | BOOL | Bit 5. 1 = fault, the drive stands still. Control bit 6 resets it. Only with *Control bits in the PLC*: separate named signals |
| `I_CURR_ACT_SORT1000` | 4–5 | INT | Motor current [0,1% In] |
| `I_PI3_SORT1000` | 6–7 | WORD | Reserved, always 0. Only with *Control bits in the PLC*: one word (WORD) |

</details>

<details>
<summary><b>Soft starter (BOOL, also AS-i)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_FWD_SORT1000` | 2.0 | BOOL | Runs forward as long as the bit is 1 |
| `Q_REV_SORT1000` | 2.1 | BOOL | Runs in reverse. Both directions at once mean stop. Only with *Reversing operation* |
| `Q_RST_SORT1000` | 2.2 | BOOL | Edge resets the fault |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_STATE_0_SORT1000` | 2.0 | BOOL | State_1/State_0: 00 fault, 01 ready |
| `I_STATE_1_SORT1000` | 2.1 | BOOL | 10 running with warning, 11 running |

</details>

<details>
<summary><b>Contactor / direct on line (BOOL)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_RUN_SORT1000` | 2.0 | BOOL | Runs the drive forward as long as the bit is 1 |
| `Q_REV_SORT1000` | 2.1 | BOOL | Runs in reverse. Both directions at once mean stop. Only with *Reversing operation* |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_MS_OK_SORT1000` | 2.0 | BOOL | Drops to 0 after an overload. Motor circuit breaker on |

</details>

<details>
<summary><b>All settings (31)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Length | 0.9 m | 0.4–3 m |
| Width | 0.6 m | 0.2–2 m |
| Transport height | 0.8 m | 0.1–6 m |
| Divert angle | 45° | 30°; 45°; 60° |
| Directions | left and right | left and right; left; right |
| Switching time | 150 ms | 50–1000 ms |
| Speed 100% | 0.8 m/s | 0.05–3 m/s |
| Drive: Ramp 0–100% | 0.4 s | 0–10 s |
| Drive | Basic inverter, terminal control (BOOL) | Basic inverter (start, speed, status); Basic inverter, terminal control (BOOL); Advanced inverter (start, speed, status); Advanced inverter, drive profile bits (telegram 1); Advanced inverter, profile bits and motor current; Advanced inverter, simple bits and ramp from the PLC; Soft starter (BOOL, also AS-i); Contactor / direct on line (BOOL); Always on (no I/O) |
| Drive: Control bits in the PLC | separate named signals | separate named signals; one word (WORD) |
| Drive: Control from the PLC | start and direction, always 100% | start and direction, always 100%; start, direction, FAST/SLOW; speed in percent (SINT) |
| Drive: Control from the PLC | start, always 100% | start, always 100%; start, FAST/SLOW |
| Drive: Motor power | match to the load | match to the load; 0,12 kW; 0,18 kW; 0,25 kW; 0,37 kW; 0,55 kW; 0,75 kW; 1,1 kW; 1,5 kW; 2,2 kW; 3 kW; 4 kW |
| Drive: Permitted load (0 = no check) | 100 kg | 0–5000 kg |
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
| Side guides | Auto (open at junctions) | Auto (open at junctions); Left only; Right only; None |
| Support legs | on | on, off |
| Leg bracing | Automatic, by height | Automatic, by height; None; H frame; Truss |

</details>

↑ Top · [All devices](../devices.md)

## SWD in a conveyor

<img src="../img/swdr.webp" width="420" alt="SWD in a conveyor">

A wheel sorter built into a long roller conveyor. The rollers make room for it, and the belt of the conveyor drives its wheels, so it always runs at the speed of the conveyor and stops with it.

### What you can do

- Point at the place on a roller conveyor driven by one belt. One conveyor can hold several of them.
- Read the distance from the start of the conveyor while you drag, or type it in the panel.
- Dock an angled spur to its side: it snaps into place and the side guide opens.
- Three rows of wheels (0.4 m) are enough for common cartons and totes. A longer sorter turns only the rows at the docked spur.
- The PLC only turns the wheels. Interlock the turn: wheels must not turn under a carton.

**Simulate fault:** The wheels stay at their last angle. They still turn with the conveyor.

### Signals

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_DIV_L_SWD1000` | 0.0 | BOOL | Turns the wheels to the left. Neither bit, or both, means straight on. Only with *Directions*: left and right or left |
| `Q_DIV_R_SWD1000` | 0.1 | BOOL | Turns the wheels to the right. Only with *Directions*: left and right or right |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_POS_STR_SWD1000` | 0.0 | BOOL | Wheels point straight on |
| `I_POS_L_SWD1000` | 0.1 | BOOL | Wheels fully turned to the left. Only with *Directions*: left and right or left |
| `I_POS_R_SWD1000` | 0.2 | BOOL | Wheels fully turned to the right. Only with *Directions*: left and right or right |

<details>
<summary><b>All settings (4)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Length | 0.9 m | 0.3–1.5 m |
| Divert angle | 45° | 30°; 45°; 60° |
| Directions | left and right | left and right; left; right |
| Switching time | 150 ms | 50–1000 ms |

</details>

↑ Top · [All devices](../devices.md)

## 90° transfer

<img src="../img/transfer.webp" width="420" alt="90° transfer">

A roller section with belts that rise between the rollers and carry goods out at a right angle.

### What you can do

- Hold goods on it by stopping its drive.
- Write the sequence: stop the item, raise the belts, move it out, lower the belts.
- Set the lifting time and the speed of the cross belts. It is separate from the speed of the rollers.
- Choose one of the drives below. The program assigns the matching signals and address size. A basic inverter has a few settings, an advanced one also has speed limits, an S-curve, a current limit, a brake and automatic fault reset.
- Set the *Permitted load* and see what your program does when the drive overheats, or stop the motor with *Block drive*.
- With a geared motor, choose the *Motor power*. The panel shows the recommended power for the load, the highest load for the chosen motor and the whole calculation.

**Simulate fault:** The rollers and belts stop. Lifting still works. The drive stops and reports a fault in its own way, for example by a bit, a state or a fault code.

### Signals

#### Signals of the device

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_RAISE_XFER1000` | 0.0 | BOOL | Lifts the belts above the rollers |
| `Q_BELT_L_XFER1000` | 0.1 | BOOL | Runs the belts to the left |
| `Q_BELT_R_XFER1000` | 0.2 | BOOL | Runs the belts to the right |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_LS_UP_XFER1000` | 0.0 | BOOL | Upper end position |
| `I_LS_DN_XFER1000` | 0.1 | BOOL | Lower end position |

#### Signals of the drive

The default is *Basic inverter, terminal control (BOOL)*. Open another one to see its signals.

<details open>
<summary><b>Basic inverter, terminal control (BOOL)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_FWD_XFER1000` | 2.0 | BOOL | Runs forward as long as the bit is 1 |
| `Q_REV_XFER1000` | 2.1 | BOOL | Runs in reverse. Both directions at once mean stop. Only with *Reversing operation* |
| `Q_RST_XFER1000` | 2.2 | BOOL | Edge resets the fault |
| `Q_FAST_XFER1000` | 2.3 | BOOL | Selects the speed. 0 = slow speed, 1 = 100%. Only with *Control from the PLC*: start, FAST/SLOW |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_RDY_XFER1000` | 2.0 | BOOL | Ready: powered and without a fault |
| `I_FLT_XFER1000` | 2.2 | BOOL | Fault: the drive is switched off |

</details>

<details>
<summary><b>Basic inverter (start, speed, status)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_RUN_XFER1000` | 2.0 | BOOL | Runs the drive forward as long as the bit is 1 |
| `Q_REV_XFER1000` | 2.1 | BOOL | Runs in reverse. Both directions at once mean stop. Only with *Reversing operation* |
| `Q_RST_XFER1000` | 2.2 | BOOL | Edge resets the fault |
| `Q_SPD_SP_XFER1000` | 4–5 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_RDY_XFER1000` | 2.0 | BOOL | Ready: powered and without a fault |
| `I_RUN_FB_XFER1000` | 2.1 | BOOL | Running feedback. The drive is turning |
| `I_FLT_XFER1000` | 2.2 | BOOL | Fault: the drive is switched off |
| `I_AT_SPD_XFER1000` | 2.3 | BOOL | The set speed has been reached |
| `I_SPD_ACT_XFER1000` | 4–5 | INT | Actual speed. 16384 = 100% |

</details>

<details>
<summary><b>Advanced inverter (start, speed, status)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_RUN_XFER1000` | 2.0 | BOOL | Runs the drive forward as long as the bit is 1 |
| `Q_REV_XFER1000` | 2.1 | BOOL | Runs in reverse. Both directions at once mean stop. Only with *Reversing operation* |
| `Q_RST_XFER1000` | 2.2 | BOOL | Edge resets the fault |
| `Q_SPD_SP_XFER1000` | 4–5 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_RDY_XFER1000` | 2.0 | BOOL | Ready: powered and without a fault |
| `I_RUN_FB_XFER1000` | 2.1 | BOOL | Running feedback. The drive is turning |
| `I_FLT_XFER1000` | 2.2 | BOOL | Fault: the drive is switched off |
| `I_AT_SPD_XFER1000` | 2.3 | BOOL | The set speed has been reached |
| `I_WARN_XFER1000` | 2.4 | BOOL | 1 = the motor is overheating, but the drive still runs |
| `I_SPD_ACT_XFER1000` | 4–5 | INT | Actual speed. 16384 = 100% |

</details>

<details>
<summary><b>Advanced inverter, drive profile bits (telegram 1)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_STW1_XFER1000` | 2–3 | WORD | Control word: 16#047E, then 16#047F. Only with *Control bits in the PLC*: one word (WORD) |
| `Q_PLC_CTRL_XFER1000` | 2.2 | BOOL | Bit 10. 1 = the drive follows the PLC. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_DIR_REV_XFER1000` | 2.3 | BOOL | Bit 11. 1 = runs backwards. Only with *Reversing operation* |
| `Q_ON_XFER1000` | 3.0 | BOOL | Bit 0. 1 = switches the drive on, 0 = brakes and switches it off. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_COAST_XFER1000` | 3.1 | BOOL | Bit 1. 0 = cuts off the motor at once. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_QSTOP_XFER1000` | 3.2 | BOOL | Bit 2. 0 = fastest braking. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_OP_EN_XFER1000` | 3.3 | BOOL | Bit 3. 1 = the motor may turn. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RAMP_EN_XFER1000` | 3.4 | BOOL | Bit 4. 0 = the speed drops to zero at once, without a ramp. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RAMP_RUN_XFER1000` | 3.5 | BOOL | Bit 5. 0 = the speed stays as it is now. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_SP_EN_XFER1000` | 3.6 | BOOL | Bit 6. 0 = the setpoint counts as zero and the drive slows down on the ramp. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RST_XFER1000` | 3.7 | BOOL | Bit 7. A change from 0 to 1 resets the fault. Only with *Control bits in the PLC*: separate named signals |
| `Q_SPD_SP_XFER1000` | 4–5 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_SPD_OK_XFER1000` | 2.0 | BOOL | Bit 8. 1 = the speed is within 10% of the setpoint. Only with *Control bits in the PLC*: separate named signals |
| `I_ZSW1_XFER1000` | 2–3 | WORD | Bit 3 fault, bit 7 warning. Only with *Control bits in the PLC*: one word (WORD) |
| `I_CTRL_REQ_XFER1000` | 2.1 | BOOL | Bit 9. 1 = the drive expects control from the PLC. Only with *Control bits in the PLC*: separate named signals |
| `I_AT_SPD_XFER1000` | 2.2 | BOOL | Bit 10. 1 = the set speed has been reached. Only with *Control bits in the PLC*: separate named signals |
| `I_CURR_OK_XFER1000` | 2.3 | BOOL | Bit 11. 0 = the drive has reached its current limit. Only with *Control bits in the PLC*: separate named signals |
| `I_MTR_OK_XFER1000` | 2.5 | BOOL | Bit 13. 0 = the motor is too hot. Only with *Control bits in the PLC*: separate named signals |
| `I_FWD_FB_XFER1000` | 2.6 | BOOL | Bit 14. 1 = running forwards or stopped. Only with *Control bits in the PLC*: separate named signals |
| `I_INV_OK_XFER1000` | 2.7 | BOOL | Bit 15. 1 = the inverter is not overloaded. Always 1 in the simulation. Only with *Control bits in the PLC*: separate named signals |
| `I_RDY_ON_XFER1000` | 3.0 | BOOL | Bit 0. 1 = can be switched on: powered, no fault and not inhibited. Only with *Control bits in the PLC*: separate named signals |
| `I_ON_STS_XFER1000` | 3.1 | BOOL | Bit 1. 1 = switched on by bit 0. Only with *Control bits in the PLC*: separate named signals |
| `I_RUN_FB_XFER1000` | 3.2 | BOOL | Bit 2. 1 = the drive runs and follows the speed setpoint. Only with *Control bits in the PLC*: separate named signals |
| `I_FLT_XFER1000` | 3.3 | BOOL | Bit 3. 1 = fault, the drive stands still. Control bit 7 resets it. Only with *Control bits in the PLC*: separate named signals |
| `I_NO_COAST_XFER1000` | 3.4 | BOOL | Bit 4. 0 = the motor is cut off by control bit 1. Only with *Control bits in the PLC*: separate named signals |
| `I_NO_QSTOP_XFER1000` | 3.5 | BOOL | Bit 5. 0 = the quick stop from control bit 2 is active. Only with *Control bits in the PLC*: separate named signals |
| `I_ON_INH_XFER1000` | 3.6 | BOOL | Bit 6. 1 = cannot be switched on until control bit 0 returns to 0. Only with *Control bits in the PLC*: separate named signals |
| `I_WARN_XFER1000` | 3.7 | BOOL | Bit 7. 1 = the motor is overheating, but the drive still runs. Only with *Control bits in the PLC*: separate named signals |
| `I_SPD_ACT_XFER1000` | 4–5 | INT | Actual speed. 16384 = 100% |

</details>

<details>
<summary><b>Advanced inverter, profile bits and motor current</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_STW_XFER1000` | 2–3 | WORD | Control word: 16#047E, then 16#047F. Only with *Control bits in the PLC*: one word (WORD) |
| `Q_PLC_CTRL_XFER1000` | 2.2 | BOOL | Bit 10. 1 = the drive follows the PLC. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_DIR_REV_XFER1000` | 2.4 | BOOL | Bit 12. 1 = runs backwards. Only with *Reversing operation* |
| `Q_ON_XFER1000` | 3.0 | BOOL | Bit 0. 1 = switches the drive on, 0 = brakes and switches it off. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_COAST_XFER1000` | 3.1 | BOOL | Bit 1. 0 = cuts off the motor at once. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_QSTOP_XFER1000` | 3.2 | BOOL | Bit 2. 0 = fastest braking. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_OP_EN_XFER1000` | 3.3 | BOOL | Bit 3. 1 = the motor may turn. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RAMP_EN_XFER1000` | 3.4 | BOOL | Bit 4. 0 = the speed drops to zero at once, without a ramp. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RAMP_RUN_XFER1000` | 3.5 | BOOL | Bit 5. 0 = the speed stays as it is now. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_SP_EN_XFER1000` | 3.6 | BOOL | Bit 6. 0 = the setpoint counts as zero and the drive slows down on the ramp. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RST_XFER1000` | 3.7 | BOOL | Bit 7. A change from 0 to 1 resets the fault. Only with *Control bits in the PLC*: separate named signals |
| `Q_SPD_SP_XFER1000` | 4–5 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_AT_SPD_XFER1000` | 2.0 | BOOL | Bit 8. 1 = the set speed has been reached. Only with *Control bits in the PLC*: separate named signals |
| `I_ZSW_XFER1000` | 2–3 | WORD | Bit 3 fault, bit 7 warning, bit 8 speed reached. Only with *Control bits in the PLC*: one word (WORD) |
| `I_CTRL_REQ_XFER1000` | 2.1 | BOOL | Bit 9. 1 = the drive expects control from the PLC. Only with *Control bits in the PLC*: separate named signals |
| `I_FWD_FB_XFER1000` | 2.3 | BOOL | Bit 11. 1 = running forwards. Only with *Control bits in the PLC*: separate named signals |
| `I_REV_FB_XFER1000` | 2.4 | BOOL | Bit 12. 1 = running backwards. Only with *Control bits in the PLC*: separate named signals |
| `I_RDY_ON_XFER1000` | 3.0 | BOOL | Bit 0. 1 = can be switched on: powered, no fault and not inhibited. Only with *Control bits in the PLC*: separate named signals |
| `I_ON_STS_XFER1000` | 3.1 | BOOL | Bit 1. 1 = switched on by bit 0. Only with *Control bits in the PLC*: separate named signals |
| `I_RUN_FB_XFER1000` | 3.2 | BOOL | Bit 2. 1 = the drive runs and follows the speed setpoint. Only with *Control bits in the PLC*: separate named signals |
| `I_FLT_XFER1000` | 3.3 | BOOL | Bit 3. 1 = fault, the drive stands still. Control bit 7 resets it. Only with *Control bits in the PLC*: separate named signals |
| `I_NO_COAST_XFER1000` | 3.4 | BOOL | Bit 4. 0 = the motor is cut off by control bit 1. Only with *Control bits in the PLC*: separate named signals |
| `I_NO_QSTOP_XFER1000` | 3.5 | BOOL | Bit 5. 0 = the quick stop from control bit 2 is active. Only with *Control bits in the PLC*: separate named signals |
| `I_ON_INH_XFER1000` | 3.6 | BOOL | Bit 6. 1 = cannot be switched on until control bit 0 returns to 0. Only with *Control bits in the PLC*: separate named signals |
| `I_WARN_XFER1000` | 3.7 | BOOL | Bit 7. 1 = the motor is overheating, but the drive still runs. Only with *Control bits in the PLC*: separate named signals |
| `I_SPD_ACT_XFER1000` | 4–5 | INT | Actual speed. 16384 = 100% |
| `I_CURR_ACT_XFER1000` | 6–7 | INT | Motor current [0,1% In] |

</details>

<details>
<summary><b>Advanced inverter, simple bits and ramp from the PLC</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_PO1_XFER1000` | 2–3 | WORD | Control: 16#0006 = run, 16#0040 = reset. Only with *Control bits in the PLC*: one word (WORD) |
| `Q_INHIBIT_XFER1000` | 3.0 | BOOL | Bit 0. 1 = the drive is inhibited. Set 0 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_QSTOP_XFER1000` | 3.1 | BOOL | Bit 1. 0 = fastest braking. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RUN_XFER1000` | 3.2 | BOOL | Bit 2. 1 = runs at the set speed, 0 = brakes on the ramp. Only with *Control bits in the PLC*: separate named signals |
| `Q_RST_XFER1000` | 3.6 | BOOL | Bit 6. A change from 0 to 1 resets the fault. Only with *Control bits in the PLC*: separate named signals |
| `Q_SPD_SP_XFER1000` | 4–5 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |
| `Q_RAMP_T_XFER1000` | 6–7 | INT | Ramp [ms], 0 = from the parameter |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_STATE_XFER1000` | 2 | BYTE | 2 stopped, 4 running; with a fault 84 overload, 8 motor blocked. Only with *Control bits in the PLC*: separate named signals |
| `I_PI1_XFER1000` | 2–3 | WORD | Bit 5 fault, bits 8–15 state or fault code. Only with *Control bits in the PLC*: one word (WORD) |
| `I_RUN_FB_XFER1000` | 3.0 | BOOL | Bit 0. 1 = the drive runs and follows the speed setpoint. Only with *Control bits in the PLC*: separate named signals |
| `I_RDY_XFER1000` | 3.1 | BOOL | Bit 1. 1 = powered and without a fault. Only with *Control bits in the PLC*: separate named signals |
| `I_PD_OK_XFER1000` | 3.2 | BOOL | Bit 2. 1 = the drive accepts data from the PLC. Only with *Control bits in the PLC*: separate named signals |
| `I_FLT_XFER1000` | 3.5 | BOOL | Bit 5. 1 = fault, the drive stands still. Control bit 6 resets it. Only with *Control bits in the PLC*: separate named signals |
| `I_CURR_ACT_XFER1000` | 4–5 | INT | Motor current [0,1% In] |
| `I_PI3_XFER1000` | 6–7 | WORD | Reserved, always 0. Only with *Control bits in the PLC*: one word (WORD) |

</details>

<details>
<summary><b>Soft starter (BOOL, also AS-i)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_FWD_XFER1000` | 2.0 | BOOL | Runs forward as long as the bit is 1 |
| `Q_REV_XFER1000` | 2.1 | BOOL | Runs in reverse. Both directions at once mean stop. Only with *Reversing operation* |
| `Q_RST_XFER1000` | 2.2 | BOOL | Edge resets the fault |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_STATE_0_XFER1000` | 2.0 | BOOL | State_1/State_0: 00 fault, 01 ready |
| `I_STATE_1_XFER1000` | 2.1 | BOOL | 10 running with warning, 11 running |

</details>

<details>
<summary><b>Contactor / direct on line (BOOL)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_RUN_XFER1000` | 2.0 | BOOL | Runs the drive forward as long as the bit is 1 |
| `Q_REV_XFER1000` | 2.1 | BOOL | Runs in reverse. Both directions at once mean stop. Only with *Reversing operation* |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_MS_OK_XFER1000` | 2.0 | BOOL | Drops to 0 after an overload. Motor circuit breaker on |

</details>

<details>
<summary><b>All settings (30)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Length | 0.8 m | 0.4–3 m |
| Width | 0.6 m | 0.2–2 m |
| Transport height | 0.8 m | 0.1–6 m |
| Belt speed | 0.5 m/s | 0.05–2 m/s |
| Lifting time | 400 ms | 50–3000 ms |
| Speed 100% | 0.5 m/s | 0.05–3 m/s |
| Drive: Ramp 0–100% | 0.4 s | 0–10 s |
| Drive | Basic inverter, terminal control (BOOL) | Basic inverter (start, speed, status); Basic inverter, terminal control (BOOL); Advanced inverter (start, speed, status); Advanced inverter, drive profile bits (telegram 1); Advanced inverter, profile bits and motor current; Advanced inverter, simple bits and ramp from the PLC; Soft starter (BOOL, also AS-i); Contactor / direct on line (BOOL); Always on (no I/O) |
| Drive: Control bits in the PLC | separate named signals | separate named signals; one word (WORD) |
| Drive: Control from the PLC | start and direction, always 100% | start and direction, always 100%; start, direction, FAST/SLOW; speed in percent (SINT) |
| Drive: Control from the PLC | start, always 100% | start, always 100%; start, FAST/SLOW |
| Drive: Motor power | match to the load | match to the load; 0,12 kW; 0,18 kW; 0,25 kW; 0,37 kW; 0,55 kW; 0,75 kW; 1,1 kW; 1,5 kW; 2,2 kW; 3 kW; 4 kW |
| Drive: Permitted load (0 = no check) | 100 kg | 0–5000 kg |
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
| Side guides | Auto (open at junctions) | Auto (open at junctions); Left only; Right only; None |
| Support legs | on | on, off |
| Leg bracing | Automatic, by height | Automatic, by height; None; H frame; Truss |

</details>

↑ Top · [All devices](../devices.md)

## 90° transfer in a conveyor

<img src="../img/transr.webp" width="420" alt="90° transfer in a conveyor">

A 90° transfer built into a long roller conveyor driven by one belt. The rollers and the lifting cross belts take their drive from that belt. A sensor placed on the transfer holds every item in position until the PLC lets it go straight on, left or right.

### What you can do

- Choose the stop blade when you add the transfer or later: none, lowered together with the release signal, or driven by its own PLC signal.
- Point at the place on the conveyor with zone sensors or on a roller conveyor driven by one belt. One conveyor can hold several transfers.
- Write the sequence: wait for the sensor, raise the belts, check that the exit is free, run the belts, wait until the item has left, lower the belts. The belts always run when the PLC gives the signal: the simulator does not look at occupancy.
- Set the speed of the cross belts: 0 gives the speed of the conveyor, another value is their speed when the conveyor runs at 100%.
- Add extra conditions separately for the straight, left and right exit. For the sides they only change the inputs OK_L and OK_R.
- Let goods go straight on with one signal. To let them pass by themselves, switch this signal off in the signal list.
- Goods can leave sideways, but not enter from the side.

**Simulate fault:** The rollers and belts stop, and the lift stays where it is.

### Signals

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_RAISE_XFER1000` | 0.0 | BOOL | Lifts the belts above the rollers. Raise them only when IN_POS = 1 |
| `Q_BELT_L_XFER1000` | 0.1 | BOOL | The belts run to the left as long as the bit is 1. They move goods when they are up |
| `Q_BELT_R_XFER1000` | 0.2 | BOOL | The belts run to the right as long as the bit is 1 |
| `Q_REL_XFER1000` | 0.3 | BOOL | Goods may go straight on. Without it they stay on the transfer. 1 = goods may go straight; without it they stop at the transfer sensor |
| `Q_BLADE_XFER1000` | 0.4 | BOOL | 1 = stop blade up. 1 = stop blade up, stops the goods. Only with *Stop blade*: its own PLC signal |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_LS_UP_XFER1000` | 0.0 | BOOL | Upper end position |
| `I_LS_DN_XFER1000` | 0.1 | BOOL | Lower end position |
| `I_OK_STR_XFER1000` | 0.4 | BOOL | 1 = the straight exit is free |
| `I_OK_L_XFER1000` | 0.5 | BOOL | 1 = the left exit is free |
| `I_OK_R_XFER1000` | 0.6 | BOOL | 1 = the right exit is free |
| `I_BLADE_XFER1000` | 0.7 | BOOL | 1 = stop blade up. 1 = the stop blade is up. Only with *Stop blade*: its own PLC signal |

<details>
<summary><b>All settings (4)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Length | 0.8 m | 0.4–1.5 m |
| Belt speed (0 = as the conveyor) | 0 m/s | 0–2 m/s |
| Lifting time | 400 ms | 50–3000 ms |
| Stop blade | no stop blade | no stop blade; lowers with the Release signal; its own PLC signal |

</details>

↑ Top · [All devices](../devices.md)

## Turntable

<img src="../img/turn.webp" width="420" alt="Turntable">

A roller platform that rotates by 90° and hands goods over in another direction.

### What you can do

- Set the rotation and roller speed.
- Connect conveyors on up to four sides.
- Set the *Permitted load* and see what your program does when the drive overheats, or stop the motor with *Block drive*.

**Simulate fault:** Rotation and rollers stop, and FLT turns on. Clear the fault and reset it with an edge of RST.

### Signals

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_TURN_0_TURN1000` | 0.0 | BOOL | Rotates to 0° |
| `Q_TURN_90_TURN1000` | 0.1 | BOOL | Rotates to 90° |
| `Q_ROLL_FWD_TURN1000` | 0.4 | BOOL | Runs the rollers of the platform forward |
| `Q_ROLL_REV_TURN1000` | 0.5 | BOOL | Runs the rollers of the platform in reverse |
| `Q_RST_TURN1000` | 0.6 | BOOL | Edge resets the fault |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_POS_0_TURN1000` | 0.0 | BOOL | Position 0° reached |
| `I_POS_90_TURN1000` | 0.1 | BOOL | Position 90° reached |
| `I_FLT_TURN1000` | 0.6 | BOOL | Fault: the drive is switched off. Rotation drive off |
| `I_ANGLE_TURN1000` | 2–3 | INT | Actual angle [0.1°] |

<details>
<summary><b>All settings (7)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Diameter / length | 1.2 m | 0.5–3 m |
| Width | 0.6 m | 0.2–2 m |
| Transport height | 0.8 m | 0.2–6 m |
| Roller speed | 0.5 m/s | 0.05–2 m/s |
| Drive: Rotation speed | 45 °/s | 5–180 °/s |
| Drive: Permitted load (0 = no check) | 100 kg | 0–5000 kg |
| Drive: Safety zone (STO) | – |  |

</details>

↑ Top · [All devices](../devices.md)

## Pusher

<img src="../img/pusher.webp" width="420" alt="Pusher">

A paddle on a pneumatic cylinder beside the conveyor that pushes goods sideways into a chute or onto another lane.

### What you can do

- Set the paddle width, speed and side, and the cylinder type.
- Work out the right moment from a photo eye and a timer or an encoder.
- Check the end positions and detect a paddle that did not get there in time.

**Simulate fault:** The paddle stops where it is.

### Signals

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_EXT_PUSH1000` | 0.0 | BOOL | Valve coil: 1 = extends the paddle, 0 = retracts it |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_LS_EXT_PUSH1000` | 0.0 | BOOL | Reed switch at the front of the cylinder: fully extended |
| `I_LS_RET_PUSH1000` | 0.1 | BOOL | Reed switch at the rear of the cylinder: fully retracted |

<details>
<summary><b>All settings (6)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Conveyor width | 0.6 m | 0.2–3 m |
| Transport height | 0.8 m | 0.1–6 m |
| Paddle width | 0.4 m | 0.1–1.5 m |
| Speed | 1 m/s | 0.1–4 m/s |
| Mounted on side | left | left; right |
| Cylinder | single | single; double; with two guide rods |

</details>

↑ Top · [All devices](../devices.md)

## Stopper

<img src="../img/stopper.webp" width="420" alt="Stopper">

A bar that rises between the rollers and holds goods.

### What you can do

- Choose what happens without a signal: passing or blocking. The name of the output changes with it.
- Meter goods, create gaps and hold items for reading or weighing.

**Simulate fault:** The bar does not move.

### Signals

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_BLOCK_STPR1000` | 0.0 | BOOL | 1 = stopper raised, goods are held |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_LS_UP_STPR1000` | 0.0 | BOOL | Upper end position |
| `I_LS_DN_STPR1000` | 0.1 | BOOL | Lower end position |

<details>
<summary><b>All settings (4)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Width | 0.6 m | 0.2–3 m |
| Transport height | 0.8 m | 0.1–6 m |
| State without signal | lowered (pass) | lowered (pass); raised (block) |
| Movement time | 150 ms | 20–2000 ms |

</details>

↑ Top · [All devices](../devices.md)
