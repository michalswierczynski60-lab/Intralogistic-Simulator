# Vertical and storage

[← All devices](../devices.md)

- [Vertical lift](#vertical-lift)
- [Stacker crane with rack (ASRS)](#stacker-crane-with-rack-asrs)

## Vertical lift

<img src="../img/lift.webp" width="420" alt="Vertical lift">

A platform with one or two roller conveyors that carries goods between levels.

### What you can do

- Put two conveyors on the platform: joined in line like one ordinary conveyor, side by side or one above the other. Each one has its own direction bits, occupied signal and sensors.
- Choose for each conveyor whether it runs in both directions or only in one.
- Choose for each conveyor two photo eyes, at the start and the end, or a single one at the start, in the middle or at the end.
- Use the clearance sensors on both sides to stop the lift when a carrier sticks out or falls off. Choose 1, 2 or 3 sensors for each side and the distance between them. Set by an offset where they look: just outside the platform, or between the last rollers.
- Enter any list of levels. Each one gets its own position sensor.
- Set the height of the lift. It limits the travel: the platform can go up to 0.9 m below the top of the frame, also above the highest level.
- Command the servo drive as in PLCopen Motion Control: one bit for each MC_ block, with position, speed and ramps in mm.
- Or choose another control: a positioning telegram with 8 data words, the CiA 402 profile, direction bits, or a simple positioner.
- Choose a simple lift with a plain motor on top. It runs up or down and knows its position only from sensors. Set the sensors in a table or on the mast. Each one has a name and its own signal.
- Choose an incremental encoder and practise homing.
- Set the lifting capacity and test an overload, or block the drive.

**Simulate fault:** The axis and the platform rollers stop and a fault is reported. Clear it and then reset it.

### Signals

<details open>
<summary><b>Signals: PLCopen servo (MC_ blocks in the PLC)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_EN_LIFT1000` | 0.0 | BOOL | Switches the drive on. MC_Power.Enable |
| `Q_HOME_LIFT1000` | 0.1 | BOOL | Drives to the lowest level and sets the position. With an absolute encoder it is done at once. MC_Home.Execute |
| `Q_MOVE_ABS_LIFT1000` | 0.2 | BOOL | Moves to the position POS_SP. MC_MoveAbsolute.Execute |
| `Q_MOVE_REL_LIFT1000` | 0.3 | BOOL | Moves by the distance DIST_SP, negative = down. MC_MoveRelative.Execute |
| `Q_MOVE_VEL_LIFT1000` | 0.4 | BOOL | Moves at the speed SPD_SP until another command, negative = down. MC_MoveVelocity.Execute |
| `Q_HALT_LIFT1000` | 0.5 | BOOL | Brakes to standstill. A new command can take over. MC_Halt.Execute |
| `Q_STOP_LIFT1000` | 0.6 | BOOL | Brakes to standstill and blocks other commands as long as the bit is 1. MC_Stop.Execute |
| `Q_RST_LIFT1000` | 0.7 | BOOL | MC_Reset.Execute |
| `Q_JOG_FWD_LIFT1000` | 1.0 | BOOL | Moves up as long as the bit is 1. MC_MoveJog.JogForward: up |
| `Q_JOG_REV_LIFT1000` | 1.1 | BOOL | Moves down as long as the bit is 1. MC_MoveJog.JogBackward: down |
| `Q_FOLLOW_LIFT1000` | 1.2 | BOOL | As long as the bit is 1, the lift follows POS_SP continuously. The axis follows the position of an axis in the PLC |
| `Q_ROLL_FWD_LIFT1000` | 1.4 | BOOL | Runs the rollers of conveyor 1 forward. Only with *Conveyor 1: direction*: both ways or forward only |
| `Q_ROLL_REV_LIFT1000` | 1.5 | BOOL | Runs the rollers of conveyor 1 in reverse. Only with *Conveyor 1: direction*: both ways or reverse only |
| `Q_ROLL2_FWD_LIFT1000` | 1.6 | BOOL | Runs the rollers of conveyor 2 forward. Only with *Conveyors on the platform*: two joined in line or two side by side or two, one above the other and *Conveyor 2: direction*: both ways or forward only |
| `Q_ROLL2_REV_LIFT1000` | 1.7 | BOOL | Runs the rollers of conveyor 2 in reverse. Only with *Conveyors on the platform*: two joined in line or two side by side or two, one above the other and *Conveyor 2: direction*: both ways or reverse only |
| `Q_POS_SP_LIFT1000` | 4–7 | REAL | Target position. Position [mm] |
| `Q_DIST_SP_LIFT1000` | 8–11 | REAL | Distance of a relative move. Distance [mm] |
| `Q_SPD_SP_LIFT1000` | 12–15 | REAL | Speed setpoint. Velocity [mm/s], 0 = from the panel |
| `Q_ACC_SP_LIFT1000` | 16–19 | REAL | Acceleration. Acceleration [mm/s²], 0 = from the panel |
| `Q_DEC_SP_LIFT1000` | 20–23 | REAL | Deceleration. Deceleration [mm/s²], 0 = from the panel |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_ON_STS_LIFT1000` | 0.0 | BOOL | Drive is on and ready for commands. MC_Power.Status |
| `I_HOMED_LIFT1000` | 0.1 | BOOL | The axis knows its position. The position is known |
| `I_DONE_LIFT1000` | 0.2 | BOOL | The last command is finished. Done |
| `I_BUSY_LIFT1000` | 0.3 | BOOL | A command is running. Busy |
| `I_ACTIVE_LIFT1000` | 0.4 | BOOL | A command controls the axis. Active |
| `I_CMD_ABT_LIFT1000` | 0.5 | BOOL | A command was interrupted by another one, or the drive was switched off. CommandAborted |
| `I_ERR_LIFT1000` | 0.6 | BOOL | A command was refused or the drive has a fault. Error |
| `I_AT_SPD_LIFT1000` | 0.7 | BOOL | MOVE_VEL has reached its speed. InVelocity |
| `I_OCC_LIFT1000` | 1.0 | BOOL | Goods are on conveyor 1 |
| `I_PE_BEG_LIFT1000` | 1.1 | BOOL | Start of the conveyor. Photo eye: 1 = goods. Only with *Conveyor 1: sensors*: two: start and end or one at the start |
| `I_PE_MID_LIFT1000` | 1.1 | BOOL | Middle of the conveyor. Photo eye: 1 = goods. Only with *Conveyor 1: sensors*: one in the middle |
| `I_PE_END_LIFT1000` | 1.2 | BOOL | End of the conveyor. Photo eye: 1 = goods. Only with *Conveyor 1: sensors*: two: start and end or one at the end |
| `I_OCC2_LIFT1000` | 1.3 | BOOL | Goods are on conveyor 2. Only with *Conveyors on the platform*: two joined in line or two side by side or two, one above the other |
| `I_PE2_BEG_LIFT1000` | 1.4 | BOOL | Start of conveyor 2. Photo eye: 1 = goods. Only with *Conveyors on the platform*: two joined in line or two side by side or two, one above the other and *Conveyor 2: sensors*: two: start and end or one at the start |
| `I_PE2_MID_LIFT1000` | 1.4 | BOOL | Middle of conveyor 2. Photo eye: 1 = goods. Only with *Conveyor 2: sensors*: one in the middle |
| `I_PE2_END_LIFT1000` | 1.5 | BOOL | End of conveyor 2. Photo eye: 1 = goods. Only with *Conveyors on the platform*: two joined in line or two side by side or two, one above the other and *Conveyor 2: sensors*: two: start and end or one at the end |
| `I_GAP_BEG_LIFT1000` | 1.6 | BOOL | Clearance at the start of the platform. 1 = clear, 0 = something sticks out. Only with *Clearance sensors on both sides* |
| `I_GAP_END_LIFT1000` | 1.7 | BOOL | Clearance at the end of the platform. 1 = clear, 0 = something sticks out. Only with *Clearance sensors on both sides* |
| `I_ERR_ID_LIFT1000` | 2–3 | WORD | Number of the error, from the list for S7-1500. ErrorID |
| `I_POS_ACT_LIFT1000` | 4–7 | REAL | Actual position. Actual position [mm] |
| `I_SPD_ACT_LIFT1000` | 8–11 | REAL | Actual speed [mm/s] |
| `I_AXIS_ST_LIFT1000` | 12–13 | INT | State of the axis. 0 disabled, 1 standstill, 2 homing, 3 discrete motion, 4 continuous motion, 5 stopping, 6 error stop, 7 synchronized motion |
| `I_ALM_ID_LIFT1000` | 14–15 | INT | Cause of a drive fault. 1 overload, 2 motor blocked, 3 upper limit, 4 lower limit, 5 fault from the panel |
| `I_LS_1_LIFT1000` … `I_LS_2_LIFT1000` | 16.0 … 16.1 | BOOL | Position sensor |
| `I_GAP_BEG2_LIFT1000` | 17.0 | BOOL | Clearance at the start, sensor 2. Only with 2 or 3 sensors on each side. 1 = clear, 0 = something sticks out. Only with *Clearance sensors on both sides* |
| `I_GAP_BEG3_LIFT1000` | 17.1 | BOOL | Clearance at the start, sensor 3. Only with 3 sensors on each side. 1 = clear, 0 = something sticks out. Only with *Clearance sensors on both sides* |
| `I_GAP_END2_LIFT1000` | 17.2 | BOOL | Clearance at the end, sensor 2. Only with 2 or 3 sensors on each side. 1 = clear, 0 = something sticks out. Only with *Clearance sensors on both sides* |
| `I_GAP_END3_LIFT1000` | 17.3 | BOOL | Clearance at the end, sensor 3. Only with 3 sensors on each side. 1 = clear, 0 = something sticks out. Only with *Clearance sensors on both sides* |

</details>

<details>
<summary><b>Signals: Positioning servo, 8 data words (PROFINET)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_PO1_CTRL_LIFT1000` | 0–1 | WORD | Bits 0 and 1 enable, 4/5 jog up/down, 7 start, 8 fault reset |
| `Q_PO2_SPD_LIFT1000` | 2–3 | INT | Speed setpoint [mm/s], 0 = standstill |
| `Q_PO3_ACC_LIFT1000` | 4–5 | INT | Acceleration [mm/s²], must be above 0 |
| `Q_PO4_DEC_LIFT1000` | 6–7 | INT | Deceleration [mm/s²], must be above 0 |
| `Q_PO6_MODE_LIFT1000` | 10–11 | INT | Operating mode. 100 jog, 200 speed, 300 homing, 400 position, 401 relative position |
| `Q_PO7_8_POS_LIFT1000` | 12–15 | DINT | Position setpoint [mm] |
| `Q_ROLL_FWD_LIFT1000` | 16.0 | BOOL | Runs the rollers of conveyor 1 forward. Only with *Conveyor 1: direction*: both ways or forward only |
| `Q_ROLL_REV_LIFT1000` | 16.1 | BOOL | Runs the rollers of conveyor 1 in reverse. Only with *Conveyor 1: direction*: both ways or reverse only |
| `Q_ROLL2_FWD_LIFT1000` | 16.2 | BOOL | Runs the rollers of conveyor 2 forward. Only with *Conveyors on the platform*: two joined in line or two side by side or two, one above the other and *Conveyor 2: direction*: both ways or forward only |
| `Q_ROLL2_REV_LIFT1000` | 16.3 | BOOL | Runs the rollers of conveyor 2 in reverse. Only with *Conveyors on the platform*: two joined in line or two side by side or two, one above the other and *Conveyor 2: direction*: both ways or reverse only |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_PI1_STS_LIFT1000` | 0–1 | WORD | Bits: 0 ready, 2 energized, 4 moving, 5 homed, 7 in position, 8 fault, 9 warning |
| `I_PI2_SPD_LIFT1000` | 2–3 | INT | Actual speed [mm/s] |
| `I_PI3_FLT_LIFT1000` | 4–5 | WORD | High byte fault, low byte subfault; without a fault the FCB number |
| `I_PI4_TORQ_LIFT1000` | 6–7 | INT | Actual torque [0.1%] |
| `I_PI6_MODE_LIFT1000` | 10–11 | INT | Active mode |
| `I_PI7_8_POS_LIFT1000` | 12–15 | DINT | Actual position [mm] |
| `I_OCC_LIFT1000` | 16.0 | BOOL | Goods are on conveyor 1 |
| `I_PE_BEG_LIFT1000` | 16.1 | BOOL | Start of the conveyor. Photo eye: 1 = goods. Only with *Conveyor 1: sensors*: two: start and end or one at the start |
| `I_PE_MID_LIFT1000` | 16.1 | BOOL | Middle of the conveyor. Photo eye: 1 = goods. Only with *Conveyor 1: sensors*: one in the middle |
| `I_PE_END_LIFT1000` | 16.2 | BOOL | End of the conveyor. Photo eye: 1 = goods. Only with *Conveyor 1: sensors*: two: start and end or one at the end |
| `I_OCC2_LIFT1000` | 16.3 | BOOL | Goods are on conveyor 2. Only with *Conveyors on the platform*: two joined in line or two side by side or two, one above the other |
| `I_PE2_BEG_LIFT1000` | 16.4 | BOOL | Start of conveyor 2. Photo eye: 1 = goods. Only with *Conveyors on the platform*: two joined in line or two side by side or two, one above the other and *Conveyor 2: sensors*: two: start and end or one at the start |
| `I_PE2_MID_LIFT1000` | 16.4 | BOOL | Middle of conveyor 2. Photo eye: 1 = goods. Only with *Conveyor 2: sensors*: one in the middle |
| `I_PE2_END_LIFT1000` | 16.5 | BOOL | End of conveyor 2. Photo eye: 1 = goods. Only with *Conveyors on the platform*: two joined in line or two side by side or two, one above the other and *Conveyor 2: sensors*: two: start and end or one at the end |
| `I_GAP_BEG_LIFT1000` | 16.6 | BOOL | Clearance at the start of the platform. 1 = clear, 0 = something sticks out. Only with *Clearance sensors on both sides* |
| `I_GAP_END_LIFT1000` | 16.7 | BOOL | Clearance at the end of the platform. 1 = clear, 0 = something sticks out. Only with *Clearance sensors on both sides* |
| `I_LS_1_LIFT1000` … `I_LS_2_LIFT1000` | 17.0 … 17.1 | BOOL | Position sensor |
| `I_GAP_BEG2_LIFT1000` | 18.0 | BOOL | Clearance at the start, sensor 2. Only with 2 or 3 sensors on each side. 1 = clear, 0 = something sticks out. Only with *Clearance sensors on both sides* |
| `I_GAP_BEG3_LIFT1000` | 18.1 | BOOL | Clearance at the start, sensor 3. Only with 3 sensors on each side. 1 = clear, 0 = something sticks out. Only with *Clearance sensors on both sides* |
| `I_GAP_END2_LIFT1000` | 18.2 | BOOL | Clearance at the end, sensor 2. Only with 2 or 3 sensors on each side. 1 = clear, 0 = something sticks out. Only with *Clearance sensors on both sides* |
| `I_GAP_END3_LIFT1000` | 18.3 | BOOL | Clearance at the end, sensor 3. Only with 3 sensors on each side. 1 = clear, 0 = something sticks out. Only with *Clearance sensors on both sides* |

</details>

<details>
<summary><b>Signals: CiA 402 / IEC 61800-7-201 profile (EtherCAT)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_CW_6040_LIFT1000` | 0–1 | WORD | Start-up: 16#0006, 16#0007, 16#000F, bit 4 new position, bit 7 reset |
| `Q_MODE_6060_LIFT1000` | 2 | SINT | Operating mode. 1 position, 3 speed, 6 homing |
| `Q_POS_607A_LIFT1000` | 4–7 | DINT | Target position [mm] |
| `Q_SPD_6081_LIFT1000` | 8–11 | DINT | Positioning speed [mm/s], 0 = standstill |
| `Q_ACC_6083_LIFT1000` | 12–15 | DINT | Acceleration [mm/s²], must be above 0 |
| `Q_DEC_6084_LIFT1000` | 16–19 | DINT | Deceleration [mm/s²], must be above 0 |
| `Q_SPD_60FF_LIFT1000` | 20–23 | DINT | Speed setpoint. Mode 3 [mm/s] |
| `Q_ROLL_FWD_LIFT1000` | 24.0 | BOOL | Runs the rollers of conveyor 1 forward. Only with *Conveyor 1: direction*: both ways or forward only |
| `Q_ROLL_REV_LIFT1000` | 24.1 | BOOL | Runs the rollers of conveyor 1 in reverse. Only with *Conveyor 1: direction*: both ways or reverse only |
| `Q_ROLL2_FWD_LIFT1000` | 24.2 | BOOL | Runs the rollers of conveyor 2 forward. Only with *Conveyors on the platform*: two joined in line or two side by side or two, one above the other and *Conveyor 2: direction*: both ways or forward only |
| `Q_ROLL2_REV_LIFT1000` | 24.3 | BOOL | Runs the rollers of conveyor 2 in reverse. Only with *Conveyors on the platform*: two joined in line or two side by side or two, one above the other and *Conveyor 2: direction*: both ways or reverse only |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_SW_6041_LIFT1000` | 0–1 | WORD | 16#xx27 running, bit 3 fault, bit 10 target reached |
| `I_MODE_6061_LIFT1000` | 2 | SINT | Active mode |
| `I_POS_6064_LIFT1000` | 4–7 | DINT | Actual position [mm] |
| `I_SPD_606C_LIFT1000` | 8–11 | DINT | Actual speed [mm/s] |
| `I_FLT_603F_LIFT1000` | 12–13 | WORD | Fault code. 16#2310 overload, 16#7121 motor blocked |
| `I_OCC_LIFT1000` | 14.0 | BOOL | Goods are on conveyor 1 |
| `I_PE_BEG_LIFT1000` | 14.1 | BOOL | Start of the conveyor. Photo eye: 1 = goods. Only with *Conveyor 1: sensors*: two: start and end or one at the start |
| `I_PE_MID_LIFT1000` | 14.1 | BOOL | Middle of the conveyor. Photo eye: 1 = goods. Only with *Conveyor 1: sensors*: one in the middle |
| `I_PE_END_LIFT1000` | 14.2 | BOOL | End of the conveyor. Photo eye: 1 = goods. Only with *Conveyor 1: sensors*: two: start and end or one at the end |
| `I_OCC2_LIFT1000` | 14.3 | BOOL | Goods are on conveyor 2. Only with *Conveyors on the platform*: two joined in line or two side by side or two, one above the other |
| `I_PE2_BEG_LIFT1000` | 14.4 | BOOL | Start of conveyor 2. Photo eye: 1 = goods. Only with *Conveyors on the platform*: two joined in line or two side by side or two, one above the other and *Conveyor 2: sensors*: two: start and end or one at the start |
| `I_PE2_MID_LIFT1000` | 14.4 | BOOL | Middle of conveyor 2. Photo eye: 1 = goods. Only with *Conveyor 2: sensors*: one in the middle |
| `I_PE2_END_LIFT1000` | 14.5 | BOOL | End of conveyor 2. Photo eye: 1 = goods. Only with *Conveyors on the platform*: two joined in line or two side by side or two, one above the other and *Conveyor 2: sensors*: two: start and end or one at the end |
| `I_GAP_BEG_LIFT1000` | 14.6 | BOOL | Clearance at the start of the platform. 1 = clear, 0 = something sticks out. Only with *Clearance sensors on both sides* |
| `I_GAP_END_LIFT1000` | 14.7 | BOOL | Clearance at the end of the platform. 1 = clear, 0 = something sticks out. Only with *Clearance sensors on both sides* |
| `I_LS_1_LIFT1000` … `I_LS_2_LIFT1000` | 15.0 … 15.1 | BOOL | Position sensor |
| `I_GAP_BEG2_LIFT1000` | 16.0 | BOOL | Clearance at the start, sensor 2. Only with 2 or 3 sensors on each side. 1 = clear, 0 = something sticks out. Only with *Clearance sensors on both sides* |
| `I_GAP_BEG3_LIFT1000` | 16.1 | BOOL | Clearance at the start, sensor 3. Only with 3 sensors on each side. 1 = clear, 0 = something sticks out. Only with *Clearance sensors on both sides* |
| `I_GAP_END2_LIFT1000` | 16.2 | BOOL | Clearance at the end, sensor 2. Only with 2 or 3 sensors on each side. 1 = clear, 0 = something sticks out. Only with *Clearance sensors on both sides* |
| `I_GAP_END3_LIFT1000` | 16.3 | BOOL | Clearance at the end, sensor 3. Only with 3 sensors on each side. 1 = clear, 0 = something sticks out. Only with *Clearance sensors on both sides* |

</details>

<details>
<summary><b>Signals: Direction bits + position sensors / Positioner: setpoint and actual [mm]</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_UP_LIFT1000` | 0.0 | BOOL | Drives up as long as the bit is 1. Only with *Drive and control*: Direction bits + position sensors |
| `Q_DN_LIFT1000` | 0.1 | BOOL | Drives down as long as the bit is 1. Only with *Drive and control*: Direction bits + position sensors |
| `Q_SLOW_LIFT1000` | 0.2 | BOOL | Reduced speed. 20% speed. Only with *Drive and control*: Direction bits + position sensors |
| `Q_EN_LIFT1000` | 0.3 | BOOL | Switches the drive on. Only with *Drive and control*: Positioner: setpoint and actual [mm] |
| `Q_ROLL_FWD_LIFT1000` | 0.4 | BOOL | Runs the rollers of conveyor 1 forward. Only with *Conveyor 1: direction*: both ways or forward only |
| `Q_ROLL_REV_LIFT1000` | 0.5 | BOOL | Runs the rollers of conveyor 1 in reverse. Only with *Conveyor 1: direction*: both ways or reverse only |
| `Q_RST_LIFT1000` | 0.6 | BOOL | Edge resets the fault |
| `Q_ROLL2_FWD_LIFT1000` | 1.0 | BOOL | Runs the rollers of conveyor 2 forward. Only with *Conveyors on the platform*: two joined in line or two side by side or two, one above the other and *Conveyor 2: direction*: both ways or forward only |
| `Q_ROLL2_REV_LIFT1000` | 1.1 | BOOL | Runs the rollers of conveyor 2 in reverse. Only with *Conveyors on the platform*: two joined in line or two side by side or two, one above the other and *Conveyor 2: direction*: both ways or reverse only |
| `Q_POS_SP_LIFT1000` | 2–3 | INT | Target position [mm]. Only with *Drive and control*: Positioner: setpoint and actual [mm] |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_IN_POS_LIFT1000` | 0.0 | BOOL | Target position reached. Only with *Drive and control*: Positioner: setpoint and actual [mm] |
| `I_OCC_LIFT1000` | 0.1 | BOOL | Goods are on conveyor 1 |
| `I_FLT_LIFT1000` | 0.6 | BOOL | Fault: the drive is switched off. Axis drive off |
| `I_PE_BEG_LIFT1000` | 1.0 | BOOL | Start of the conveyor. Photo eye: 1 = goods. Only with *Conveyor 1: sensors*: two: start and end or one at the start |
| `I_PE_MID_LIFT1000` | 1.0 | BOOL | Middle of the conveyor. Photo eye: 1 = goods. Only with *Conveyor 1: sensors*: one in the middle |
| `I_PE_END_LIFT1000` | 1.1 | BOOL | End of the conveyor. Photo eye: 1 = goods. Only with *Conveyor 1: sensors*: two: start and end or one at the end |
| `I_OCC2_LIFT1000` | 1.2 | BOOL | Goods are on conveyor 2. Only with *Conveyors on the platform*: two joined in line or two side by side or two, one above the other |
| `I_PE2_BEG_LIFT1000` | 1.3 | BOOL | Start of conveyor 2. Photo eye: 1 = goods. Only with *Conveyors on the platform*: two joined in line or two side by side or two, one above the other and *Conveyor 2: sensors*: two: start and end or one at the start |
| `I_PE2_MID_LIFT1000` | 1.3 | BOOL | Middle of conveyor 2. Photo eye: 1 = goods. Only with *Conveyor 2: sensors*: one in the middle |
| `I_PE2_END_LIFT1000` | 1.4 | BOOL | End of conveyor 2. Photo eye: 1 = goods. Only with *Conveyors on the platform*: two joined in line or two side by side or two, one above the other and *Conveyor 2: sensors*: two: start and end or one at the end |
| `I_GAP_BEG_LIFT1000` | 1.5 | BOOL | Clearance at the start of the platform. 1 = clear, 0 = something sticks out. Only with *Clearance sensors on both sides* |
| `I_GAP_END_LIFT1000` | 1.6 | BOOL | Clearance at the end of the platform. 1 = clear, 0 = something sticks out. Only with *Clearance sensors on both sides* |
| `I_POS_ACT_LIFT1000` | 2–3 | INT | Actual position. Absolute encoder [mm] |
| `I_LS_1_LIFT1000` … `I_LS_2_LIFT1000` | 4.0 … 4.1 | BOOL | Position sensor |
| `I_GAP_BEG2_LIFT1000` | 5.0 | BOOL | Clearance at the start, sensor 2. Only with 2 or 3 sensors on each side. 1 = clear, 0 = something sticks out. Only with *Clearance sensors on both sides* |
| `I_GAP_BEG3_LIFT1000` | 5.1 | BOOL | Clearance at the start, sensor 3. Only with 3 sensors on each side. 1 = clear, 0 = something sticks out. Only with *Clearance sensors on both sides* |
| `I_GAP_END2_LIFT1000` | 5.2 | BOOL | Clearance at the end, sensor 2. Only with 2 or 3 sensors on each side. 1 = clear, 0 = something sticks out. Only with *Clearance sensors on both sides* |
| `I_GAP_END3_LIFT1000` | 5.3 | BOOL | Clearance at the end, sensor 3. Only with 3 sensors on each side. 1 = clear, 0 = something sticks out. Only with *Clearance sensors on both sides* |

</details>

### Details

**PLCopen commands.** You can use them from the PLC with or without a technology object.

**Clearance sensors.** The sensors stand at the floor on both sides of the lift and look straight up to the top of its frame, so they see an item sticking out at any height. With 2 or 3 sensors they stand next to each other across the conveyor, at the distance you set: number 1 is on the left in the direction of flow. Each sensor has its own signal, which is 1 when the way is clear, so a loss of power also reads as "do not move". The program does not stop the lift by itself: if you drive with an item sticking out, it tilts, jams or falls.

- **Offset above 0** looks outside the platform. It does not see goods standing correctly on the lift. Goods waiting on the next conveyor must stop further away than the offset.
- **Offset below 0** looks through the nearest gap between the last rollers, to check that this section is empty.

With two conveyors side by side each one has its own set, and sensors with the same number share one signal.

The other beam direction, *across, above the rollers*, moves with the platform. The first beam looks 1 to 5 cm above the rollers and the next ones are stacked above it at the distance you set.

**Two conveyors in line** share one frame, so goods roll from one to the other without a gap. The platform is then twice as long, and the clearance sensors are at its outer ends.

**Which conveyor is number 1:** the first in the direction of flow, the left one, or the lower one. With two levels the entered levels are the heights of the lower conveyor.

<details>
<summary><b>All settings (27)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Lift height | 3.3 m | 1.2–25 m |
| Conveyors on the platform | one | one; two joined in line; two side by side; two, one above the other |
| Distance between conveyor centre lines | 0.9 m | 0.4–4 m |
| Height of the second conveyor above the first | 0.6 m | 0.3–2 m |
| Lift conveyors: Conveyor 1: direction | both ways | both ways; forward only; reverse only |
| Lift conveyors: Conveyor 1: sensors | two: start and end | two: start and end; one at the start; one in the middle; one at the end; none |
| Lift conveyors: Conveyor 2: direction | both ways | both ways; forward only; reverse only |
| Lift conveyors: Conveyor 2: sensors | two: start and end | two: start and end; one at the start; one in the middle; one at the end; none |
| Lift conveyors: Sensor distance from the conveyor end | 0.08 m | 0.02–1 m |
| Clearance check: Clearance sensors on both sides | on | on, off |
| Clearance check: Beam direction | from the bottom up | from the bottom up; across, above the rollers |
| Clearance check: Sensors on each side | 1 | 1–3 |
| Clearance check: Distance between the sensors | 0.2 m | 0.05–0.9 m |
| Clearance check: Offset at the start | 0.01 m | -0.5–0.15 m |
| Clearance check: Offset at the end | 0.01 m | -0.5–0.15 m |
| Conveyor length | 1 m | 0.4–3 m |
| Conveyor width | 0.6 m | 0.2–2 m |
| Levels [m] | 0.8; 2.4 | e.g. 0.8; 2.4; 4.0 |
| Level sensors | auto | text |
| Roller speed | 0.5 m/s | 0.05–2 m/s |
| Drive: Drive and control | PLCopen servo (MC_ blocks in the PLC) | PLCopen servo (MC_ blocks in the PLC); Positioning servo, 8 data words (PROFINET); CiA 402 / IEC 61800-7-201 profile (EtherCAT); Simple lift: plain motor and level sensors; Direction bits + position sensors; Positioner: setpoint and actual [mm] |
| Drive: Encoder | absolute | absolute; incremental, needs homing |
| Drive: Lifting capacity (0 = no check) | 100 kg | 0–5000 kg |
| Drive: Travel speed | 0.25 m/s | 0.05–2 m/s |
| Drive: Axis speed | 0.8 m/s | 0.05–6 m/s |
| Drive: Axis acceleration | 1 m/s² | 0.1–5 m/s² |
| Drive: Safety zone (STO) | – |  |

</details>

↑ Top · [All devices](../devices.md)

## Stacker crane with rack (ASRS)

*Still in development.*

<img src="../img/crane.webp" width="420" alt="Stacker crane with rack (ASRS)">

A rack on both sides of an aisle with a crane that stores and retrieves goods. Column 1 is the station where conveyors hand goods over.

### What you can do

- Choose how the PLC sets the position: in millimetres, by the bay number on the rack or by a number from your own position table.
- Choose the load carrier: carton, tote, EUR pallet or a custom size. The rack, fork, speeds and capacity are set to match.
- Set the number of columns and levels, bay sizes and the speed of all three axes.
- Calculate bay coordinates in the program and keep a map of the warehouse.
- Write the storage and retrieval sequence. With the fork extended, travel is locked.
- Set the fork capacity and test an overload, or block the drive.

**Simulate fault:** All axes stop, and FLT turns on. Clear the fault and reset it with an edge of RST.

### Signals

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_EN_CRANE1000` | 0.0 | BOOL | Enables positioning |
| `Q_RST_CRANE1000` | 0.1 | BOOL | An edge resets the fault and the fork block |
| `Q_RAISE_CRANE1000` | 0.3 | BOOL | 1 = the fork lifts the goods, 0 = the fork is under the goods. Only with *Position setpoint*: bay number on the rack or number from the position table |
| `Q_EXT_L_CRANE1000` | 0.4 | BOOL | 1 = fork to the left, 0 = retracted. Only with *Separate signals to extend left and right* |
| `Q_EXT_R_CRANE1000` | 0.5 | BOOL | 1 = fork to the right, 0 = retracted. Only with *Separate signals to extend left and right* |
| `Q_X_SP_CRANE1000` | 2–3 | INT | Target travel position [mm], column 1 = 0. Only with *Position setpoint*: coordinates in mm |
| `Q_POS_SP_CRANE1000` | 2–3 | INT | Target position. Number from the position table. 0 = stand still. Only with *Position setpoint*: bay number on the rack or number from the position table |
| `Q_Y_SP_CRANE1000` | 4–5 | INT | Fork height [mm]. Only with *Position setpoint*: coordinates in mm |
| `Q_Z_SP_CRANE1000` | 6–7 | INT | Extension length [mm], 0 = to the middle of the bay. Only with *Position setpoint*: coordinates in mm |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_IN_POS_CRANE1000` | 0.0 | BOOL | Target position reached |
| `I_FORK_HOME_CRANE1000` | 0.1 | BOOL | Fork is in the centre, travel is allowed |
| `I_OCC_CRANE1000` | 0.2 | BOOL | Goods are on the device |
| `I_FLT_CRANE1000` | 0.3 | BOOL | Fault: the drive is switched off. Axis drive off |
| `I_ERR_CRANE1000` | 0.4 | BOOL | The error code gives the cause |
| `I_ERR_ID_CRANE1000` | 1 | BYTE | Number of the error, from the list for S7-1500. 0 none, 1 X, 2 Y, 3 fork out of range, 4 wrong number, 5 fork extended, 6 blocked by goods, 7 rack, 8 device, 9 bay occupied, 10 nothing to pick, 32 drive |
| `I_X_ACT_CRANE1000` | 2–3 | INT | Actual travel position [mm] |
| `I_Y_ACT_CRANE1000` | 4–5 | INT | Actual fork height [mm] |
| `I_Z_ACT_CRANE1000` | 6–7 | INT | Actual fork position [mm] |
| `I_POS_ACT_CRANE1000` | 8–9 | INT | Actual position. Position number, 0 = between positions. Only with *Position setpoint*: bay number on the rack or number from the position table |

### Details

**Position.** *Position setpoint* selects what the PLC writes:

- **coordinates in mm:** `X_SP`, `Y_SP` and `Z_SP`,
- **bay number on the rack:** `POS_SP` is the column and two digits of the level, e.g. 103 is column 1, level 3. The same numbers are on the rack,
- **number from the position table:** `POS_SP` is a number from the table you set in the panel.

The fork extends to both sides: `EXT_L` to the left and `EXT_R` to the right. Both bits together or none retract it. In millimetres `Z_SP` is the extension length, and 0 means the middle of the bay. With *Separate signals to extend left and right* off, a single bit `EXT` remains, and the first digit of the number (1 left, 2 right, e.g. 20103) or the sign of `Z_SP` (minus is left) selects the side. Older scenes keep this control.

With numbers, the fork extends after arrival, and `RAISE` lifts the goods (0 = the fork is under them). For totes and cartons the fork enters 40 mm below the shelf and lifts to 40 mm above it. For pallets it enters the openings 85 mm above the shelf and lifts to 150 mm. `POS_ACT` gives the number at which the crane stands. `POS_SP` = 0 means stand still.

**Blocked fork.** The fork stops before goods, the rack and other devices (errors 6–9). Reset the error with an edge of `RST` and retract the fork. Other errors disappear with their cause.

`ERR_ID` gives the cause:

| ERR_ID | Meaning |
|---|---|
| 1 | X position out of range |
| 2 | Y position out of range |
| 3 | fork extension out of range |
| 4 | there is no position with this number |
| 5 | the fork is extended, travel is blocked |
| 6 | the fork is blocked by goods |
| 7 | the fork is blocked by the rack |
| 8 | the fork is blocked by another device |
| 9 | the storage place is occupied |
| 10 | nothing to pick |
| 32 | drive is off, reset the fault |

<details>
<summary><b>All settings (22)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Position setpoint | coordinates in mm | coordinates in mm; bay number on the rack; number from the position table |
| Separate signals to extend left and right | on | on, off |
| Positions | auto | text |
| Carrier | Tote 600 × 400 mm | Carton 400 × 300 mm; Tote 600 × 400 mm; EUR pallet 1200 × 800 mm; Custom size |
| Carrier length (into the rack) | 0.6 m | 0.2–1.6 m |
| Carrier width (along the aisle) | 0.4 m | 0.15–1.4 m |
| Pallet: the fork enters its openings | off | on, off |
| Columns (with the station column) | 6 | 2–40 |
| Levels | 4 | 1–20 |
| Bay width | 0.55 m | 0.4–2 m |
| Bay height | 0.5 m | 0.3–2.5 m |
| Bay depth | 0.7 m | 0.4–1.6 m |
| Aisle width | 1 m | 0.7–2.5 m |
| Gap between station and rack | 1.2 m | 0–2 m |
| Height of level 1 | 0.8 m | 0.3–2 m |
| Travel speed X | 4 m/s | 0.2–6 m/s |
| Lifting speed Y | 2 m/s | 0.1–3 m/s |
| Fork speed Z | 1 m/s | 0.1–2 m/s |
| Acceleration | 2 m/s² | 0.2–3 m/s² |
| Drive: Fork capacity (0 = no check) | 100 kg | 0–5000 kg |
| Drive: Safety zone (STO) | – |  |
| Masts | one | one; two |

</details>

↑ Top · [All devices](../devices.md)
