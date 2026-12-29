# Safety

[← All devices](../devices.md)

- [Safety pull rope](#safety-pull-rope)
- [Fence](#fence)
- [Hinged guard](#hinged-guard)
- [Safety door](#safety-door)
- [Fence with conveyor opening](#fence-with-conveyor-opening)

## Safety pull rope

<img src="../img/rope.webp" width="420" alt="Safety pull rope">

An emergency stop rope along a conveyor. You can stop the line from any point along it. A pull, a broken rope or the E-STOP button on the switch trips it, and it stays tripped until someone presses the blue button.

**Example.** Run a rope along a long conveyor line and connect its contacts to the PLC. A worker pulls it from any point and your program stops the line. Once the cause is gone, they press the blue button on the switch and then the acknowledge button.

### What you can do

- Pull the rope with a click in the hall or with the button in its panel.
- Reset it with the blue button on the switch. This works only when the rope is tight and the E-STOP button is released.
- Stretch it by its ends along several conveyors in one line. The supports adjust by themselves, at most 3 m apart.
- Turn it to the other side of the conveyor.
- Choose the contacts that report a trip. Read it in the PLC and stop the drives in your program.

**Simulate fault:** The rope breaks: both channels drop to 0 and the switch cannot be reset until you fit a new rope.

### Signals

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_ROPE_OK_1_ESTOP1000` | 0.0 | BOOL | NC contact to PLC: 1 = rope tight and switch reset |
| `I_ROPE_OK_2_ESTOP1000` | 0.1 | BOOL | NC contact to PLC: 1 = rope tight and switch reset. Only with *Contact 2*: NC, signal to PLC or NO, signal to PLC |
| `I_TRIPPED_ESTOP1000` | 0.2 | BOOL | Auxiliary NO contact: 1 = the switch has tripped and waits for a reset. Only with *Contact 3*: NO, signal to PLC |

<details>
<summary><b>All settings (11)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Length | 3 m | 1–30 m |
| Side | right | left; right |
| Rope above transport level | 0.1 m | -0.4–0.8 m |
| Distance of the rope from the side | 0.18 m | 0.14–0.5 m |
| Contact 1 | NC, signal to PLC | NC, signal to PLC; NO, signal to PLC |
| Contact 2 | NC, signal to PLC | none; NC, signal to PLC; NO, signal to PLC |
| Contact 3 | NO, signal to PLC | none; NO, signal to PLC |
| Safety zone (STO) | – |  |
| A trip cuts off the zone | off | on, off |
| Distance (width) | 0.6 m | 0.2–8 m |
| Transport height | 0.8 m | 0–6 m |

</details>

↑ Top · [All devices](../devices.md)

## Fence

<img src="../img/fence.webp" width="420" alt="Fence">

Encloses a dangerous area. Sections snap together.

**Example.** Enclose a machine with a fence and add a safety door and an opening for the conveyor. The fence itself reports nothing; the door does.

### What you can do

- Set the length and height.
- Turn a section by 90° with R and bring it to the end of another one to make a corner.

### Signals

**Signals:** none.

<details>
<summary><b>All settings (2)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Length | 2 m | 0.5–30 m |
| Height | 2 m | 0.5–3 m |

</details>

↑ Top · [All devices](../devices.md)

## Hinged guard

<img src="../img/guard.webp" width="420" alt="Hinged guard">

A transparent flap next to a machine, hinged at the top. Its switch reports that it is closed with two channels but locks nothing, so it can also be opened during operation.

**Example.** Cover a drive that is rarely opened and that stops at once. When the guard opens, your program stops the drive and waits for an acknowledge after it closes.

### What you can do

- Open and close it with a click or with the button in its panel.
- Choose a key-operated switch or a coded sensor.
- Read it in the PLC and stop the drives in your program.

**Simulate fault:** Both channels drop to 0, even when the flap is closed.

### Signals

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_SHUT_1_GRD1000` | 0.0 | BOOL | Channel 1: 1 = guard closed |
| `I_SHUT_2_GRD1000` | 0.1 | BOOL | Channel 2: 1 = guard closed |

<details>
<summary><b>All settings (6)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Width | 1 m | 0.4–2 m |
| Flap height | 0.8 m | 0.3–1.5 m |
| Bottom edge | 0.7 m | 0.05–1.5 m |
| Switch | coded sensor | coded sensor; key-operated switch |
| Safety zone (STO) | – |  |
| Opening cuts off the zone | off | on, off |

</details>

↑ Top · [All devices](../devices.md)

## Safety door

<img src="../img/sdoor.webp" width="420" alt="Safety door">

A door in the fence of a machine, held shut by a solenoid lock. The PLC releases the lock, and only then can a person open the door.

**Example.** A door to a machine that takes long to stop. A person requests access, the PLC stops the machine and only then releases the lock. After leaving, the person closes the door and presses acknowledge outside the fence.

### What you can do

- Open and close the door by clicking its handle or window, or with the button in its panel. While it is locked, the click only shows a message.
- Choose how the lock works: power to unlock or power to lock.
- Stop the machine first, then release the lock, and let the machine start only when the door is closed and locked again.
- Use the request-to-enter button and its light, or switch them off.
- Read the closed and locked signals in the PLC and stop the drives in your program.
- Put it between two fence sections. They snap together, also at a right angle.

**Simulate fault:** The closed and locked signals of both channels drop to 0, and FLT turns on. The bolt stays where it is, so a locked door cannot be opened.

### Signals

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_UNLOCK_SDOOR1000` | 0.0 | BOOL | 1 = releases the door, 0 = locks it when closed |
| `Q_LED_PB_REQ_SDOOR1000` | 0.1 | BOOL | Light in the request-to-enter button. Only with *Request-to-enter button* |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_CLOSED_1_SDOOR1000` | 0.0 | BOOL | Channel 1: 1 = door closed |
| `I_CLOSED_2_SDOOR1000` | 0.1 | BOOL | Channel 2: 1 = door closed |
| `I_LOCKED_1_SDOOR1000` | 0.2 | BOOL | Channel 1: 1 = closed and locked |
| `I_LOCKED_2_SDOOR1000` | 0.3 | BOOL | Channel 2: 1 = closed and locked |
| `I_PB_REQ_SDOOR1000` | 0.4 | BOOL | Request-to-enter button. 1 = button pressed. Only with *Request-to-enter button* |
| `I_FLT_SDOOR1000` | 0.5 | BOOL | Fault: the drive is switched off. Lock fault, the closed and locked signals are 0 |

### Details

**Two kinds of lock.** *Power to unlock* is the usual choice: the bolt is held by a spring, output `UNLOCK` releases it, and after a power failure the door stays locked. *Power to lock* works the other way round: the output is called `LOCK`, and without power the door can be opened. It is on the same address.

**Sequence.** The bolt needs 0.2 s to move. It moves out only when the door is fully closed, so with `UNLOCK` = 0 an open door locks by itself as soon as somebody closes it. `CLOSED_1` and `CLOSED_2` tell that the door is shut, `LOCKED_1` and `LOCKED_2` that it is shut and locked. The lock does not check whether the machine has stopped. Your program has to do that:

```
VAR
  Run : BOOL; Request : BOOL; Closed : BOOL; Stopped : TON;               // Run: your start and stop of the machine
END_VAR
IF I_PB_REQ_SDOOR1000 THEN Request := TRUE; END_IF;                       // somebody wants to go in
Closed := I_LOCKED_1_SDOOR1000 AND I_LOCKED_2_SDOOR1000;
Q_RUN_CONV1000 := Run AND Closed AND NOT Request;                         // stop the machine
Q_SPD_SP_CONV1000 := 16384;                                               // speed: 100%
Stopped(IN := NOT Q_RUN_CONV1000, PT := T#2s);                            // wait until it stands still
Q_UNLOCK_SDOOR1000 := Request AND Stopped.Q;                              // now the door may be opened
Q_LED_PB_REQ_SDOOR1000 := Q_UNLOCK_SDOOR1000;                             // light: you can go in
IF I_RESET_PB1000 AND I_CLOSED_1_SDOOR1000 THEN Request := FALSE; END_IF; // lock it again
```

**Light on the lock.** Green: locked. Yellow: unlocked or open. Red: fault.

**Simplifications.** The two kinds of lock, the separate signals for closed and locked, and the locking time are the same as in typical guard locks. Real locks have two-channel safety outputs for the locked state and a single monitoring output for the closed door; here both have two channels. In some locks the bolt stays in its last position without power, here it follows the chosen kind of lock. The release is one ordinary output, and there is no escape release from the inside. The signals are ordinary inputs, not PROFIsafe. The door does not stop goods.

<details>
<summary><b>All settings (7)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Width | 1 m | 0.7–1.6 m |
| Height | 2 m | 1.8–3 m |
| Hinges, seen from the push button side | on the left side | on the left side; on the right side |
| Solenoid lock | power to unlock (locked without power) | power to unlock (locked without power); power to lock (unlocked without power) |
| Request-to-enter button | on | on, off |
| Safety zone (STO) | – |  |
| Unlocked door cuts off the zone | off | on, off |

</details>

↑ Top · [All devices](../devices.md)

## Fence with conveyor opening

<img src="../img/fpass.webp" width="420" alt="Fence with conveyor opening">

A fence section with an opening for a conveyor and the goods on it.

**Example.** Place this section where a conveyor enters a fenced cell.

### What you can do

- Put it across a conveyor: the opening moves over the conveyor and takes its width and height.
- Set the opening height in the panel or by dragging the ball at its top edge.
- Join it with fence sections and safety doors, also at 90°.

### Signals

**Signals:** none.

<details>
<summary><b>All settings (6)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Length | 2 m | 0.5–30 m |
| Height | 2 m | 0.5–3 m |
| Opening height | 0.8 m | 0.2–2.9 m |
| Opening width | 1 m | 0.3–6 m |
| Opening bottom above the floor | 0.5 m | 0–2.7 m |
| Opening offset from the middle | 0 m | -14–14 m |

</details>

↑ Top · [All devices](../devices.md)
