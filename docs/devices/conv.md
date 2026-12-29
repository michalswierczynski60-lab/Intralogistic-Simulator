# Conveyors

[← All devices](../devices.md)

- [Roller conveyor](#roller-conveyor)
- [Belt conveyor](#belt-conveyor)
- [Zoned roller conveyor (ZPA)](#zoned-roller-conveyor-zpa)
- [Belt-driven roller conveyor with sensor zones](#belt-driven-roller-conveyor-with-sensor-zones)
- [Roller curve](#roller-curve)
- [Belt curve](#belt-curve)
- [Roller merge](#roller-merge)
- [Belt merge](#belt-merge)
- [Chute / gravity conveyor](#chute--gravity-conveyor)

## Roller conveyor

<img src="../img/roller.webp" width="420" alt="Roller conveyor">

A powered straight section and the basic building block of a line. Rollers are linked by O-rings from a motor roller or driven by one belt under them.

### What you can do

- Change length, width, height and roller pitch, and drag the ends in the hall.
- Turn on skewed rollers: goods move to the left or right guide, faster at a larger angle.
- Choose one of the drives below. The program assigns the matching signals and address size. A basic inverter has a few settings, an advanced one also has speed limits, an S-curve, a current limit, a brake and automatic fault reset. O-rings go with a motor roller, the belt with a geared motor.
- Enable reversing, set the ramp and choose open or closed side guides.
- Link conveyors that meet end to end by chain to one motor (*Shared drive*). The driven ones have no signals of their own, and their addresses stay reserved. The load, a jam or a fault affects the whole group.
- Set the *Permitted load* and see what your program does when the drive overheats, or stop the motor with *Block drive*.
- With a geared motor, choose the *Motor power*. The panel shows the recommended power for the load, the highest load for the chosen motor and the whole calculation.
- Stop the drive from your PLC program when an E-STOP or a safety device trips.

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
| Length | 2 m | 0.3–30 m |
| Width | 0.6 m | 0.2–2.5 m |
| Transport height | 0.8 m | 0.1–6 m |
| Drive transmission | O-rings from a motor roller | O-rings from a motor roller; One belt from start to end, motor |
| Roller pitch | 0.1 m | 0.05–0.3 m |
| Skewed rollers | no, straight rollers | no, straight rollers; move goods to the left guide; move goods to the right guide |
| Skew angle | 5 ° | 1–30 ° |
| Speed 100% | 0.5 m/s | 0.05–3 m/s |
| Drive: Ramp 0–100% | 0.4 s | 0–10 s |
| Drive | Motor roller controller (speed, fault, current) | Motor roller controller (speed, fault, current); Basic inverter (start, speed, status); Basic inverter, terminal control (BOOL); Advanced inverter (start, speed, status); Advanced inverter, drive profile bits (telegram 1); Advanced inverter, profile bits and motor current; Advanced inverter, simple bits and ramp from the PLC; Soft starter (BOOL, also AS-i); Contactor / direct on line (BOOL); Always on (no I/O) |
| Drive: Control bits in the PLC | separate named signals | separate named signals; one word (WORD) |
| Drive: Control from the PLC | start and direction, always 100% | start and direction, always 100%; start, direction, FAST/SLOW; speed in percent (SINT) |
| Drive: Control from the PLC | start, always 100% | start, always 100%; start, FAST/SLOW |
| Drive: Motor power | match to the load | match to the load; 0,12 kW; 0,18 kW; 0,25 kW; 0,37 kW; 0,55 kW; 0,75 kW; 1,1 kW; 1,5 kW; 2,2 kW; 3 kW; 4 kW |
| Drive: Permitted load (0 = no check) | 200 kg | 0–5000 kg |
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

## Belt conveyor

<img src="../img/belt.webp" width="420" alt="Belt conveyor">

A flat belt that carries goods horizontally or up and down between levels.

### What you can do

- Set the rise to build an incline.
- Choose the belt type. On a slippery belt, goods fed from the side slide on towards the edge, but on an incline they slide down. A grip of 100% holds best.
- Choose one of the drives below. The program assigns the matching signals and address size. A basic inverter has a few settings, an advanced one also has speed limits, an S-curve, a current limit, a brake and automatic fault reset.
- Choose where the motor sits: on the drive pulley, with a belt pulley behind a guard, or under the frame. If you do not choose, a conveyor longer than 5 m gets the belt pulley.
- Enable reversing and set the ramp.
- Link conveyors that meet end to end by chain to one motor (*Shared drive*). The driven ones have no signals of their own, and their addresses stay reserved. The load, a jam or a fault affects the whole group.
- Set the *Permitted load* and see what your program does when the drive overheats, or stop the motor with *Block drive*.
- With a geared motor, choose the *Motor power*. The panel shows the recommended power for the load, the highest load for the chosen motor and the whole calculation.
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
<summary><b>All settings (33)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Length | 2 m | 0.3–30 m |
| Width | 0.6 m | 0.2–2.5 m |
| Transport height | 0.8 m | 0.1–6 m |
| Rise (outfeed − infeed) | 0 m | -5–5 m |
| Belt type | Standard grip (plain black) | High grip (rough top); Standard grip (plain black); Slippery (light green); Custom |
| Belt look | plain black | plain black; black, rough top; black with cross ribs; light green; white; blue |
| Belt grip | 60 % | 0–100 % |
| Speed 100% | 0.6 m/s | 0.05–3 m/s |
| Drive: Ramp 0–100% | 0.4 s | 0–10 s |
| Drive | Basic inverter, terminal control (BOOL) | Basic inverter (start, speed, status); Basic inverter, terminal control (BOOL); Advanced inverter (start, speed, status); Advanced inverter, drive profile bits (telegram 1); Advanced inverter, profile bits and motor current; Advanced inverter, simple bits and ramp from the PLC; Soft starter (BOOL, also AS-i); Contactor / direct on line (BOOL); Always on (no I/O) |
| Drive: Control bits in the PLC | separate named signals | separate named signals; one word (WORD) |
| Drive: Control from the PLC | start and direction, always 100% | start and direction, always 100%; start, direction, FAST/SLOW; speed in percent (SINT) |
| Drive: Control from the PLC | start, always 100% | start, always 100%; start, FAST/SLOW |
| Drive: Motor power | match to the load | match to the load; 0,12 kW; 0,18 kW; 0,25 kW; 0,37 kW; 0,55 kW; 0,75 kW; 1,1 kW; 1,5 kW; 2,2 kW; 3 kW; 4 kW |
| Drive: Permitted load (0 = no check) | 200 kg | 0–5000 kg |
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
| Drive: Motor mounting | match to the length | match to the length; on the drive pulley, in line with the conveyor; on the drive pulley, fan up; with a belt pulley behind a clear guard; under the frame |
| Side guides | Auto (open at junctions) | Auto (open at junctions); Left only; Right only; None |
| Support legs | on | on, off |
| Leg bracing | Automatic, by height | Automatic, by height; None; H frame; Truss |

</details>

↑ Top · [All devices](../devices.md)

## Zoned roller conveyor (ZPA)

<img src="../img/zpa.webp" width="420" alt="Zoned roller conveyor (ZPA)">

A roller conveyor divided into zones, each with its own motor roller. A retro-reflective photo eye stands near the end of each zone, so goods queue up without pushing against each other. The sensor at the outfeed has WAIT in its name (goods wait at the end), and the one at the infeed has FULL (the zone at the infeed is occupied).

### What you can do

- Stop the whole conveyor with EN: without it no zone runs.
- Control every zone from the PLC and write the accumulation logic yourself.
- Or leave it to the ZPA card: the zones move goods on their own by their sensors, and the PLC only releases the last one.
- Set the zone length. The number of zones, and with it the number of signals, follows from it.
- Set the permitted load of a zone. A fault clears by itself after 10 s or with RST.

**Simulate fault:** All zones stop and every zone fault bit turns on.

### Signals

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_REL_CONV1000` | 0.0 | BOOL | 1 = goods are let through. Release of the last zone. Only with *Zone logic*: ZPA card with zone sensors |
| `Q_RST_CONV1000` | 0.1 | BOOL | Edge resets the zone faults. Only with *Zone faults to the PLC* |
| `Q_EN_CONV1000` | 0.2 | BOOL | Enables positioning. 1 = zones may run, 0 = the whole conveyor stands still |
| `Q_RUN_Z1_CONV1000` … `Q_RUN_Z5_CONV1000` | 2.0 … 2.4 | BOOL | Runs the motor roller of the zone. Only with *Zone logic*: Each zone from the PLC |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_FLT_Z1_CONV1000` … `I_FLT_Z5_CONV1000` | 1.0 … 1.4 | BOOL | Zone motor roller fault. Only with *Zone faults to the PLC* |

<details>
<summary><b>All settings (12)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Length | 3 m | 0.3–30 m |
| Width | 0.6 m | 0.2–2.5 m |
| Transport height | 0.8 m | 0.1–6 m |
| Zone length | 0.6 m | 0.3–2 m |
| Speed | 0.5 m/s | 0.05–2 m/s |
| Zone logic | Each zone from the PLC | Each zone from the PLC; ZPA card with zone sensors |
| Drive: Permitted zone load (0 = no check) | 50 kg | 0–5000 kg |
| Drive: Zone faults to the PLC | on | on, off |
| Drive: Safety zone (STO) | – |  |
| Side guides | Auto (open at junctions) | Auto (open at junctions); Left only; Right only; None |
| Support legs | on | on, off |
| Leg bracing | Automatic, by height | Automatic, by height; None; H frame; Truss |

</details>

↑ Top · [All devices](../devices.md)

## Belt-driven roller conveyor with sensor zones

<img src="../img/irt.webp" width="420" alt="Belt-driven roller conveyor with sensor zones">

A long roller conveyor with one belt under all rollers. Each zone has its own pneumatic drive, switched by the sensor you place in it, so goods queue up without pushing against each other and without a PLC program. The sensor at the outfeed has WAIT in its name (goods wait at the end), and the one at the infeed has FULL (the zone at the infeed is occupied).

### What you can do

- Set the zone length. An item must be shorter than a zone.
- Release the last zone with REL, or all zones at the same time with REL_ALL.
- Point to any sensor in the hall as an extra release condition for a zone, normal or inverted.
- Set a 90° transfer or a wheel sorter into it at any place.
- Place sensors where you need them, or fill all empty zones with one button. Goods run through a zone without a sensor.
- See in the panel why a zone is stopped.
- Choose one of the drives below. The program assigns the matching signals and address size. A basic inverter has a few settings, an advanced one also has speed limits, an S-curve, a current limit, a brake and automatic fault reset.
- Set the *Permitted load* and see what your program does when the drive overheats, or stop the motor with *Block drive*.
- With a geared motor, choose the *Motor power*. The panel shows the recommended power for the load, the highest load for the chosen motor and the whole calculation.

**Simulate fault:** All zones stop with the belt. The drive stops and reports a fault in its own way, for example by a bit, a state or a fault code.

### Signals

#### Signals of the device

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_REL_CONV1000` | 0.0 | BOOL | 1 = goods are let through. Pin 2 of the last sensor: 1 = the last zone lets goods go |
| `Q_REL_ALL_CONV1000` | 0.1 | BOOL | Pin 4: 1 = all zones run at the same time |
| `Q_WAKE_CONV1000` | 0.2 | BOOL | Wakes the first zone when goods are coming. Only with *Zone sensor logic*: single accumulation with sleep after 9 s |

#### Signals of the drive

The default is *Basic inverter, terminal control (BOOL)*. Open another one to see its signals.

<details open>
<summary><b>Basic inverter, terminal control (BOOL)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_FWD_CONV1000` | 2.0 | BOOL | Runs forward as long as the bit is 1 |
| `Q_RST_CONV1000` | 2.2 | BOOL | Edge resets the fault |
| `Q_FAST_CONV1000` | 2.3 | BOOL | Selects the speed. 0 = slow speed, 1 = 100%. Only with *Control from the PLC*: start, FAST/SLOW |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_RDY_CONV1000` | 0.0 | BOOL | Ready: powered and without a fault |
| `I_FLT_CONV1000` | 0.2 | BOOL | Fault: the drive is switched off |

</details>

<details>
<summary><b>Basic inverter (start, speed, status)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_RUN_CONV1000` | 2.0 | BOOL | Runs the drive forward as long as the bit is 1 |
| `Q_RST_CONV1000` | 2.2 | BOOL | Edge resets the fault |
| `Q_SPD_SP_CONV1000` | 4–5 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |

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
<summary><b>Advanced inverter (start, speed, status)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_RUN_CONV1000` | 2.0 | BOOL | Runs the drive forward as long as the bit is 1 |
| `Q_RST_CONV1000` | 2.2 | BOOL | Edge resets the fault |
| `Q_SPD_SP_CONV1000` | 4–5 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |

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
| `Q_STW1_CONV1000` | 2–3 | WORD | Control word: 16#047E, then 16#047F. Only with *Control bits in the PLC*: one word (WORD) |
| `Q_PLC_CTRL_CONV1000` | 2.2 | BOOL | Bit 10. 1 = the drive follows the PLC. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_ON_CONV1000` | 3.0 | BOOL | Bit 0. 1 = switches the drive on, 0 = brakes and switches it off. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_COAST_CONV1000` | 3.1 | BOOL | Bit 1. 0 = cuts off the motor at once. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_QSTOP_CONV1000` | 3.2 | BOOL | Bit 2. 0 = fastest braking. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_OP_EN_CONV1000` | 3.3 | BOOL | Bit 3. 1 = the motor may turn. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RAMP_EN_CONV1000` | 3.4 | BOOL | Bit 4. 0 = the speed drops to zero at once, without a ramp. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RAMP_RUN_CONV1000` | 3.5 | BOOL | Bit 5. 0 = the speed stays as it is now. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_SP_EN_CONV1000` | 3.6 | BOOL | Bit 6. 0 = the setpoint counts as zero and the drive slows down on the ramp. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RST_CONV1000` | 3.7 | BOOL | Bit 7. A change from 0 to 1 resets the fault. Only with *Control bits in the PLC*: separate named signals |
| `Q_SPD_SP_CONV1000` | 4–5 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |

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
| `Q_STW_CONV1000` | 2–3 | WORD | Control word: 16#047E, then 16#047F. Only with *Control bits in the PLC*: one word (WORD) |
| `Q_PLC_CTRL_CONV1000` | 2.2 | BOOL | Bit 10. 1 = the drive follows the PLC. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_ON_CONV1000` | 3.0 | BOOL | Bit 0. 1 = switches the drive on, 0 = brakes and switches it off. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_COAST_CONV1000` | 3.1 | BOOL | Bit 1. 0 = cuts off the motor at once. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_QSTOP_CONV1000` | 3.2 | BOOL | Bit 2. 0 = fastest braking. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_OP_EN_CONV1000` | 3.3 | BOOL | Bit 3. 1 = the motor may turn. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RAMP_EN_CONV1000` | 3.4 | BOOL | Bit 4. 0 = the speed drops to zero at once, without a ramp. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RAMP_RUN_CONV1000` | 3.5 | BOOL | Bit 5. 0 = the speed stays as it is now. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_SP_EN_CONV1000` | 3.6 | BOOL | Bit 6. 0 = the setpoint counts as zero and the drive slows down on the ramp. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RST_CONV1000` | 3.7 | BOOL | Bit 7. A change from 0 to 1 resets the fault. Only with *Control bits in the PLC*: separate named signals |
| `Q_SPD_SP_CONV1000` | 4–5 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |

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
| `Q_PO1_CONV1000` | 2–3 | WORD | Control: 16#0006 = run, 16#0040 = reset. Only with *Control bits in the PLC*: one word (WORD) |
| `Q_INHIBIT_CONV1000` | 3.0 | BOOL | Bit 0. 1 = the drive is inhibited. Set 0 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_QSTOP_CONV1000` | 3.1 | BOOL | Bit 1. 0 = fastest braking. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RUN_CONV1000` | 3.2 | BOOL | Bit 2. 1 = runs at the set speed, 0 = brakes on the ramp. Only with *Control bits in the PLC*: separate named signals |
| `Q_RST_CONV1000` | 3.6 | BOOL | Bit 6. A change from 0 to 1 resets the fault. Only with *Control bits in the PLC*: separate named signals |
| `Q_SPD_SP_CONV1000` | 4–5 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |
| `Q_RAMP_T_CONV1000` | 6–7 | INT | Ramp [ms], 0 = from the parameter |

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
| `Q_FWD_CONV1000` | 2.0 | BOOL | Runs forward as long as the bit is 1 |
| `Q_RST_CONV1000` | 2.2 | BOOL | Edge resets the fault |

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
| `Q_RUN_CONV1000` | 2.0 | BOOL | Runs the drive forward as long as the bit is 1 |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_MS_OK_CONV1000` | 0.0 | BOOL | Drops to 0 after an overload. Motor circuit breaker on |

</details>

<details>
<summary><b>All settings (34)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Length | 6 m | 0.3–30 m |
| Width | 0.6 m | 0.2–2.5 m |
| Transport height | 0.8 m | 0.1–6 m |
| Zone length | 0.75 m | 0.4–3 m |
| Roller pitch | 0.075 m | 0.05–0.15 m |
| Zone boundaries | – | text |
| Number of zones | 0 | 0–100 |
| Zones released by the PLC | – | text |
| Accumulation: Zone sensor logic | single accumulation | single accumulation; single accumulation with sleep after 9 s |
| Accumulation: Zone drive engage time | 100 ms | 20–1000 ms |
| Speed 100% | 0.5 m/s | 0.05–3 m/s |
| Drive: Ramp 0–100% | 0.4 s | 0–10 s |
| Drive | Basic inverter, terminal control (BOOL) | Basic inverter (start, speed, status); Basic inverter, terminal control (BOOL); Advanced inverter (start, speed, status); Advanced inverter, drive profile bits (telegram 1); Advanced inverter, profile bits and motor current; Advanced inverter, simple bits and ramp from the PLC; Soft starter (BOOL, also AS-i); Contactor / direct on line (BOOL); Always on (no I/O) |
| Drive: Control bits in the PLC | separate named signals | separate named signals; one word (WORD) |
| Drive: Control from the PLC | start and direction, always 100% | start and direction, always 100%; start, direction, FAST/SLOW; speed in percent (SINT) |
| Drive: Control from the PLC | start, always 100% | start, always 100%; start, FAST/SLOW |
| Drive: Motor power | match to the load | match to the load; 0,12 kW; 0,18 kW; 0,25 kW; 0,37 kW; 0,55 kW; 0,75 kW; 1,1 kW; 1,5 kW; 2,2 kW; 3 kW; 4 kW |
| Drive: Permitted load (0 = no check) | 300 kg | 0–5000 kg |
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
| Drive: Safety zone (STO) | – |  |
| Side guides | Auto (open at junctions) | Auto (open at junctions); Left only; Right only; None |
| Support legs | on | on, off |
| Leg bracing | Automatic, by height | Automatic, by height; None; H frame; Truss |

</details>

↑ Top · [All devices](../devices.md)

## Roller curve

<img src="../img/curve.webp" width="420" alt="Roller curve">

A curve with tapered rollers that turns goods without changing their orientation on the conveyor.

### What you can do

- Set the angle from 15° to 180°, the radius and the direction.
- Choose one of the drives below. The program assigns the matching signals and address size. A basic inverter has a few settings, an advanced one also has speed limits, an S-curve, a current limit, a brake and automatic fault reset.
- Set the *Permitted load* and see what your program does when the drive overheats, or stop the motor with *Block drive*.
- With a geared motor, choose the *Motor power*. The panel shows the recommended power for the load, the highest load for the chosen motor and the whole calculation.
- Stop the drive from your PLC program when an E-STOP or a safety device trips.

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
<summary><b>All settings (30)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Angle | 90 ° | 15–180 ° |
| Centreline radius | 0.9 m | 0.4–5 m |
| Width | 0.6 m | 0.2–2 m |
| Transport height | 0.8 m | 0.1–6 m |
| Turn | to the right | to the right; to the left |
| Speed 100% | 0.5 m/s | 0.05–3 m/s |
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

## Belt curve

<img src="../img/curveb.webp" width="420" alt="Belt curve">

A belt that runs around a curve on tapered pulleys. Goods stay in one place on the belt and turn with it, so small cartons and trays pass it steadily.

### What you can do

- Set the angle from 15° to 180°, the radius and the direction. The inner radius is at least 0.2 m.
- Choose the belt type, as on a belt conveyor.
- The speed applies to the centreline: the outer edge moves faster and the inner edge slower.
- Choose one of the drives below. The program assigns the matching signals and address size. A basic inverter has a few settings, an advanced one also has speed limits, an S-curve, a current limit, a brake and automatic fault reset.
- Place the motor on the drive pulley with the fan up or in line with the conveyor. It is always on the outer side of the curve.
- Enable reversing and set the ramp.
- Set the *Permitted load* and see what your program does when the drive overheats, or stop the motor with *Block drive*.
- With a geared motor, choose the *Motor power*. The panel shows the recommended power for the load, the highest load for the chosen motor and the whole calculation.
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
<summary><b>All settings (34)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Angle | 90 ° | 15–180 ° |
| Centreline radius | 0.9 m | 0.4–5 m |
| Width | 0.6 m | 0.2–2 m |
| Transport height | 0.8 m | 0.1–6 m |
| Turn | to the right | to the right; to the left |
| Belt type | Standard grip (plain black) | High grip (rough top); Standard grip (plain black); Slippery (light green); Custom |
| Belt look | plain black | plain black; black, rough top; black with cross ribs; light green; white; blue |
| Belt grip | 60 % | 0–100 % |
| Speed 100% | 0.6 m/s | 0.05–3 m/s |
| Drive: Ramp 0–100% | 0.4 s | 0–10 s |
| Drive | Basic inverter, terminal control (BOOL) | Basic inverter (start, speed, status); Basic inverter, terminal control (BOOL); Advanced inverter (start, speed, status); Advanced inverter, drive profile bits (telegram 1); Advanced inverter, profile bits and motor current; Advanced inverter, simple bits and ramp from the PLC; Soft starter (BOOL, also AS-i); Contactor / direct on line (BOOL); Always on (no I/O) |
| Drive: Control bits in the PLC | separate named signals | separate named signals; one word (WORD) |
| Drive: Control from the PLC | start and direction, always 100% | start and direction, always 100%; start, direction, FAST/SLOW; speed in percent (SINT) |
| Drive: Control from the PLC | start, always 100% | start, always 100%; start, FAST/SLOW |
| Drive: Motor power | match to the load | match to the load; 0,12 kW; 0,18 kW; 0,25 kW; 0,37 kW; 0,55 kW; 0,75 kW; 1,1 kW; 1,5 kW; 2,2 kW; 3 kW; 4 kW |
| Drive: Permitted load (0 = no check) | 200 kg | 0–5000 kg |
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
| Drive: Motor mounting | on the drive pulley, fan up | on the drive pulley, fan up; on the drive pulley, in line with the conveyor |
| Side guides | Auto (open at junctions) | Auto (open at junctions); Left only; Right only; None |
| Support legs | on | on, off |
| Leg bracing | Automatic, by height | Automatic, by height; None; H frame; Truss |

</details>

↑ Top · [All devices](../devices.md)

## Roller merge

<img src="../img/merger.webp" width="420" alt="Roller merge">

A wide roller bed that collects items arriving next to each other and steers them to a narrower conveyor. The frame narrows from the infeed to the exit, so each roller is shorter than the one before. The rollers are skewed and pull every item sideways while it moves on.

### What you can do

- Set the infeed width and the exit width, and place the exit in the centre, on the left or on the right.
- Choose how many conveyors feed it. They snap side by side, and the next conveyor snaps to the exit.
- Leave the roller angle at 0 to fit it to the size, or set 3° to 30° yourself and see what happens when it is too small.
- Meter the infeed conveyors from your program, so that items do not jam at the exit.
- Choose one of the drives below. The program assigns the matching signals and address size. A basic inverter has a few settings, an advanced one also has speed limits, an S-curve, a current limit, a brake and automatic fault reset.
- Set the *Permitted load* and see what your program does when the drive overheats, or stop the motor with *Block drive*.
- With a geared motor, choose the *Motor power*. The panel shows the recommended power for the load, the highest load for the chosen motor and the whole calculation.
- Stop the drive from your PLC program when an E-STOP or a safety device trips.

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

### Details

**Rollers.** With the exit in the centre, the rollers form a herringbone and pull items to the centre line. With the exit on one side, all rollers lean the same way and items line up along that side. At angle 0 the rollers are skewed just enough to bring an item from the far edge to the exit within three quarters of the length. A bed that is too short for this at 30° grows on its own.

**Jams.** Items move only by friction. Two items that reach the exit side by side and do not fit wedge between the narrowing sides, as on a real merge. Feed items one after the other, at least one item length apart.

**Sensors** mounted on the merge take the width of the bed at their place.

<details>
<summary><b>All settings (33)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Length | 3 m | 1–10 m |
| Infeed width | 1.4 m | 0.4–3 m |
| Exit width | 0.6 m | 0.2–2.5 m |
| Exit position | in the centre | in the centre; on the left side; on the right side |
| Number of infeed conveyors | 2 | 1–5 |
| Transport height | 0.8 m | 0.1–6 m |
| Roller angle (0 = fitted to the size) | 0 ° | 0–30 ° |
| Roller pitch | 0.08 m | 0.06–0.15 m |
| Speed 100% | 0.6 m/s | 0.05–3 m/s |
| Drive: Ramp 0–100% | 0.4 s | 0–10 s |
| Drive | Motor roller controller (speed, fault, current) | Motor roller controller (speed, fault, current); Basic inverter (start, speed, status); Basic inverter, terminal control (BOOL); Advanced inverter (start, speed, status); Advanced inverter, drive profile bits (telegram 1); Advanced inverter, profile bits and motor current; Advanced inverter, simple bits and ramp from the PLC; Soft starter (BOOL, also AS-i); Contactor / direct on line (BOOL); Always on (no I/O) |
| Drive: Control bits in the PLC | separate named signals | separate named signals; one word (WORD) |
| Drive: Control from the PLC | start and direction, always 100% | start and direction, always 100%; start, direction, FAST/SLOW; speed in percent (SINT) |
| Drive: Control from the PLC | start, always 100% | start, always 100%; start, FAST/SLOW |
| Drive: Motor power | match to the load | match to the load; 0,12 kW; 0,18 kW; 0,25 kW; 0,37 kW; 0,55 kW; 0,75 kW; 1,1 kW; 1,5 kW; 2,2 kW; 3 kW; 4 kW |
| Drive: Permitted load (0 = no check) | 200 kg | 0–5000 kg |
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

## Belt merge

<img src="../img/mergeb.webp" width="420" alt="Belt merge">

A wide belt conveyor with rails set at an angle. The belt carries items forward and the rails guide them to a narrower exit.

### What you can do

- Set the infeed width and the exit width, and place the exit in the centre, on the left or on the right.
- Choose how many conveyors feed it. They snap side by side, and the next conveyor snaps to the exit.
- Leave the rail angle at 0 to fit it to the size, or set up to 45° yourself.
- Meter the infeed conveyors from your program, so that items do not jam between the rails.
- Choose one of the drives below. The program assigns the matching signals and address size. A basic inverter has a few settings, an advanced one also has speed limits, an S-curve, a current limit, a brake and automatic fault reset.
- Set the *Permitted load* and see what your program does when the drive overheats, or stop the motor with *Block drive*.
- With a geared motor, choose the *Motor power*. The panel shows the recommended power for the load, the highest load for the chosen motor and the whole calculation.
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

### Details

**Rails.** At angle 0 the rails stand at 15°, or steeper when the conveyor is short. Before the exit they run straight for 15 cm. The part of the belt before the rails has ordinary side guides, which open where another conveyor joins from the side. A conveyor that is too short for rails at 45° grows on its own.

**Jams.** Items slide along the rails and often turn on the way. Two items that reach the narrow part together can wedge between the rails, as on a real merge.

<details>
<summary><b>All settings (35)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Length | 3 m | 1–10 m |
| Infeed width | 1.4 m | 0.4–3 m |
| Exit width | 0.6 m | 0.2–2.5 m |
| Exit position | in the centre | in the centre; on the left side; on the right side |
| Number of infeed conveyors | 2 | 1–5 |
| Transport height | 0.8 m | 0.1–6 m |
| Rail angle (0 = fitted to the size) | 0 ° | 0–45 ° |
| Belt type | Standard grip (plain black) | High grip (rough top); Standard grip (plain black); Slippery (light green); Custom |
| Belt look | plain black | plain black; black, rough top; black with cross ribs; light green; white; blue |
| Belt grip | 60 % | 0–100 % |
| Speed 100% | 0.6 m/s | 0.05–3 m/s |
| Drive: Ramp 0–100% | 0.4 s | 0–10 s |
| Drive | Basic inverter, terminal control (BOOL) | Basic inverter (start, speed, status); Basic inverter, terminal control (BOOL); Advanced inverter (start, speed, status); Advanced inverter, drive profile bits (telegram 1); Advanced inverter, profile bits and motor current; Advanced inverter, simple bits and ramp from the PLC; Soft starter (BOOL, also AS-i); Contactor / direct on line (BOOL); Always on (no I/O) |
| Drive: Control bits in the PLC | separate named signals | separate named signals; one word (WORD) |
| Drive: Control from the PLC | start and direction, always 100% | start and direction, always 100%; start, direction, FAST/SLOW; speed in percent (SINT) |
| Drive: Control from the PLC | start, always 100% | start, always 100%; start, FAST/SLOW |
| Drive: Motor power | match to the load | match to the load; 0,12 kW; 0,18 kW; 0,25 kW; 0,37 kW; 0,55 kW; 0,75 kW; 1,1 kW; 1,5 kW; 2,2 kW; 3 kW; 4 kW |
| Drive: Permitted load (0 = no check) | 200 kg | 0–5000 kg |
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

## Chute / gravity conveyor

<img src="../img/chute.webp" width="420" alt="Chute / gravity conveyor">

An inclined slide without a drive, typically the end of a sorting lane.

### What you can do

- Set the drop and sliding speed.
- Add an end stop, so that goods collect.
- Put a photo eye on it and delay it in the program, so that you do not sort into a full lane.

### Signals

**Signals:** none.

<details>
<summary><b>All settings (9)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Length | 2 m | 0.3–30 m |
| Width | 0.6 m | 0.2–2.5 m |
| Transport height | 0.8 m | 0.1–6 m |
| Drop (outfeed − infeed) | -0.3 m | -4–0 m |
| Sliding speed | 0.8 m/s | 0.1–3 m/s |
| End stop | on | on, off |
| Side guides | Auto (open at junctions) | Auto (open at junctions); Left only; Right only; None |
| Support legs | on | on, off |
| Leg bracing | Automatic, by height | Automatic, by height; None; H frame; Truss |

</details>

↑ Top · [All devices](../devices.md)
