# Panels and signals

[← All devices](../devices.md)

- [Main control cabinet](#main-control-cabinet)
- [Power supply panel](#power-supply-panel)
- [Push-button box](#push-button-box)
- [Signal tower](#signal-tower)
- [LCD display](#lcd-display)

## Main control cabinet

<img src="../img/cabinet.webp" width="420" alt="Main control cabinet">

The main cabinet with a control panel on the door and components inside. Its push buttons, main switch and E-STOP send signals to the PLC.

**Example.** One panel starts and stops the whole line. Your program reads START, STOP and E-STOP from its door, runs the conveyors and switches the lights.

### What you can do

- Add push buttons, lights, switches, contactors, relays and power supplies. Each gets its own bits, up to 24 added components.
- Save the cabinet as a template and use it in other scenes.
- Operate the panel with the mouse, open the door and switch components inside.
- Block a contactor armature to simulate a welded or dead contactor.

**Simulate fault:** The panel loses its power and its signals drop to 0. You can also simulate the fault of a single component in the interior editor: it stops supplying voltage.

### Signals

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_K1_CP1000` | 0.0 | BOOL | Contactor coil |
| `Q_LED_PB_START_CP1000` | 0.1 | BOOL | Illumination |
| `Q_LED_PB_RESET_CP1000` | 0.2 | BOOL | Illumination |
| `Q_LED_FLT_CP1000` | 0.3 | BOOL | Fault light |
| `Q_LED_ESTOP_CP1000` | 0.4 | BOOL | LED in the head, independent of the contact |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_Q0_ON_CP1000` | 0.0 | BOOL | Main switch |
| `I_PB_START_CP1000` | 0.1 | BOOL | Push button. NO |
| `I_PB_STOP_CP1000` | 0.2 | BOOL | Push button. NC |
| `I_PB_RESET_CP1000` | 0.3 | BOOL | Push button. NO |
| `I_ESTOP_OK_CP1000` | 0.4 | BOOL | 0 = pressed. NC, signal to PLC |
| `I_AUTO_CP1000` | 0.5 | BOOL | Selector switch. 1 = right position |
| `I_K1_FB_CP1000` | 0.6 | BOOL | NO contact, 1 = contactor on |

**Components you can add.** Each one gets its own free bits. The tag starts with the name you give the component.

| Component | Signals |
|---|---|
| Push button | `I_PB_S1_CP1000`: NO<br>`Q_LED_PB_S1_CP1000`: Illumination |
| Lamp | `Q_LED_H1_CP1000` |
| 2-position switch | `I_S1_CP1000`: 1 = right position |
| 3-position switch | `I_S1_1_CP1000`: 1 = left position<br>`I_S1_2_CP1000`: 1 = right position |
| E-STOP | `I_ES1_OK_CP1000`: NC, signal to PLC<br>`Q_LED_ES1_CP1000`: LED in the head, independent of the contact |
| LCD display | `Q_D1_CP1000`: Value on the display |
| Motor circuit breaker (3-pole, on the rail) | `I_F1_OK_CP1000`: Auxiliary contact, 1 = on |
| Contactor 7 A (3 kW at 400 V, 24 V DC coil) | `Q_K1_CP1000`: Contactor coil<br>`I_K1_FB_CP1000`: NO contact, 1 = contactor on |
| Contactor 25 A (11 kW at 400 V, 24 V DC coil) | `Q_K1_CP1000`: Contactor coil<br>`I_K1_FB_CP1000`: NO contact, 1 = contactor on |
| Power supply 24 V DC, 20 A (3-phase) | `I_T1_DC_OK_CP1000`: Contact 13-14, 1 = output voltage OK |
| Power supply 48 V DC, 10 A (3-phase) | `I_T1_DC_OK_CP1000`: Contact 13-14, 1 = output voltage OK |
| Circuit breaker 1P C10 (with auxiliary contact) | `I_F1_OK_CP1000`: Auxiliary contact, 1 = on |
| Relay 6 mm, 6 A (narrow, changeover contact) | `Q_K1_CP1000`: Relay coil<br>`I_K1_NO_CP1000`: 1 = relay energized |
| Relay 15 mm, 16 A (with socket, changeover contact) | `Q_K1_CP1000`: Relay coil<br>`I_K1_NO_CP1000`: 1 = relay energized |

<details>
<summary><b>All settings (8)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Width | 1.2 m | 0.6–4 m |
| Depth | 0.5 m | 0.3–0.8 m |
| Height | 2 m | 1.2–2.2 m |
| Supplies zone | – |  |
| Drives need contactor K1 | off | on, off |
| Colour | #d5d8d6 | any colour |
| HMI panel position, X | 0 m | -3–3 m |
| HMI panel position, Y | 0 m | 0–3 m |

</details>

↑ Top · [All devices](../devices.md)

## Power supply panel

<img src="../img/power.webp" width="420" alt="Power supply panel">

A cabinet that supplies devices with 400 V AC, 48 V DC or 24 V DC through contactors, power supplies and circuit breakers.

### What you can do

- Choose the output voltage and arrange the interior yourself.
- Choose in a device which component feeds it. Without that voltage the device really stops working.
- Switch the power supply and contactors on in sequence and check their feedback contacts.
- Open the door, trip a breaker or block an armature.

**Simulate fault:** You simulate the fault of a single component: it stops supplying voltage.

### Signals

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_LED_PWR_PDP1000` | 1.0 | BOOL | Power light |
| `Q_K1_PDP1000` | 1.2 | BOOL | Contactor coil |
| `Q_K2_PDP1000` | 1.7 | BOOL | Relay coil. Only with *Output supply*: 48 V DC or 24 V DC |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_Q1_ON_PDP1000` | 0.0 | BOOL | Main switch |
| `I_F1_OK_PDP1000` | 2.2 | BOOL | Auxiliary contact, 1 = on |
| `I_K1_FB_PDP1000` | 2.4 | BOOL | NO contact, 1 = contactor on |
| `I_T1_DC_OK_PDP1000` | 2.6 | BOOL | Contact 13-14, 1 = output voltage OK |
| `I_F4_OK_PDP1000` | 3.0 | BOOL | Auxiliary contact, 1 = on |
| `I_F5_OK_PDP1000` | 3.2 | BOOL | Auxiliary contact, 1 = on |
| `I_F6_OK_PDP1000` | 3.4 | BOOL | Auxiliary contact, 1 = on. Only with *Output supply*: 48 V DC or 24 V DC |

**Components you can add.** Each one gets its own free bits. The tag starts with the name you give the component.

| Component | Signals |
|---|---|
| Push button | `I_PB_S1_PDP1000`: NO<br>`Q_LED_PB_S1_PDP1000`: Illumination |
| Lamp | `Q_LED_H1_PDP1000` |
| 2-position switch | `I_S1_PDP1000`: 1 = right position |
| 3-position switch | `I_S1_1_PDP1000`: 1 = left position<br>`I_S1_2_PDP1000`: 1 = right position |
| E-STOP | `I_ES1_OK_PDP1000`: NC, signal to PLC<br>`Q_LED_ES1_PDP1000`: LED in the head, independent of the contact |
| LCD display | `Q_D1_PDP1000`: Value on the display |
| Motor circuit breaker (3-pole, on the rail) | `I_F1_OK_PDP1000`: Auxiliary contact, 1 = on |
| Contactor 7 A (3 kW at 400 V, 24 V DC coil) | `Q_K1_PDP1000`: Contactor coil<br>`I_K1_FB_PDP1000`: NO contact, 1 = contactor on |
| Contactor 25 A (11 kW at 400 V, 24 V DC coil) | `Q_K1_PDP1000`: Contactor coil<br>`I_K1_FB_PDP1000`: NO contact, 1 = contactor on |
| Power supply 24 V DC, 20 A (3-phase) | `I_T1_DC_OK_PDP1000`: Contact 13-14, 1 = output voltage OK |
| Power supply 48 V DC, 10 A (3-phase) | `I_T1_DC_OK_PDP1000`: Contact 13-14, 1 = output voltage OK |
| Circuit breaker 1P C10 (with auxiliary contact) | `I_F1_OK_PDP1000`: Auxiliary contact, 1 = on |
| Relay 6 mm, 6 A (narrow, changeover contact) | `Q_K1_PDP1000`: Relay coil<br>`I_K1_NO_PDP1000`: 1 = relay energized |
| Relay 15 mm, 16 A (with socket, changeover contact) | `Q_K1_PDP1000`: Relay coil<br>`I_K1_NO_PDP1000`: 1 = relay energized |

<details>
<summary><b>All settings (6)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Output supply | 24 V DC | 400 V AC; 48 V DC; 24 V DC |
| Width | 0.6 m | 0.4–2.4 m |
| Depth | 0.3 m | 0.25–0.8 m |
| Height | 1.2 m | 0.8–2.2 m |
| E-STOP zone of this panel | – |  |
| Colour | #d5d8d6 | any colour |

</details>

↑ Top · [All devices](../devices.md)

## Push-button box

<img src="../img/button.webp" width="420" alt="Push-button box">

A box with one element or a set of your own: push buttons, lights, selector switches and E-STOPs. You operate it with the mouse.

**Example.** Place an E-STOP at every workstation and stop the line in the PLC program when its contact opens. Place the acknowledge button where the whole line is in view.

### What you can do

- Choose the *Mounting*: on its own post, on a conveyor at a right angle, on its side, or flat along it with the buttons facing up, as at a packing station. A new or dragged box snaps to a nearby conveyor by itself and moves along with it. Turning the box goes through the mountings.
- Set each push button to momentary or latching, and raised or flush.
- Open *Edit front panel* to add up to 16 elements, name and move them and set the size of the enclosure.
- Save the box as a template and use it in other scenes.
- Or choose one of five ready elements. STOP and E-STOP have NC contacts, so 1 means not pressed.
- Light up START, RESET and the LED in the head of the E-STOP from the PLC. The LED has its own output and does not depend on the contact.
- An E-STOP latches until you release it. Read it in the PLC and stop the drives in your program.

**Simulate fault:** STOP and E-STOP: the signal drops to 0, like a broken wire. START, RESET and the switch are not affected. In a box with an edited front panel all inputs drop to 0 and the lights go out.

### Signals

<details open>
<summary><b>Signals: START</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_LED_PB1000` | 0.0 | BOOL | Light in the push button, LED in the head of the E-STOP |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_START_PB1000` | 0.0 | BOOL | Push button. NO |
| `I_START_2_PB1000` | 0.1 | BOOL | NC. Only with *Contact 2*: NO (normally open) or NC (normally closed) |
| `I_START_3_PB1000` | 0.2 | BOOL | NC. Only with *Contact 3*: NO (normally open) or NC (normally closed) |

</details>

<details>
<summary><b>Signals: STOP</b></summary>

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_STOP_PB1000` | 0.0 | BOOL | Push button. NC |
| `I_STOP_2_PB1000` | 0.1 | BOOL | NC. Only with *Contact 2*: NO (normally open) or NC (normally closed) |
| `I_STOP_3_PB1000` | 0.2 | BOOL | NC. Only with *Contact 3*: NO (normally open) or NC (normally closed) |

</details>

<details>
<summary><b>Signals: RESET</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_LED_PB1000` | 0.0 | BOOL | Light in the push button, LED in the head of the E-STOP |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_RESET_PB1000` | 0.0 | BOOL | Push button. NO |
| `I_RESET_2_PB1000` | 0.1 | BOOL | NC. Only with *Contact 2*: NO (normally open) or NC (normally closed) |
| `I_RESET_3_PB1000` | 0.2 | BOOL | NC. Only with *Contact 3*: NO (normally open) or NC (normally closed) |

</details>

<details>
<summary><b>Signals: E-STOP</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_LED_PB1000` | 0.0 | BOOL | Light in the push button, LED in the head of the E-STOP. LED in the head, independent of the contact |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_ESTOP_OK_PB1000` | 0.0 | BOOL | 0 = pressed. NC, signal to PLC |
| `I_ESTOP_PRESSED_2_PB1000` | 0.1 | BOOL | NO, signal to PLC. Only with *Contact 2*: NC, signal to PLC or NO, signal to PLC |
| `I_ESTOP_PRESSED_3_PB1000` | 0.2 | BOOL | NO, signal to PLC. Only with *Contact 3*: NO, signal to PLC |

</details>

<details>
<summary><b>Signals: 0/1 switch</b></summary>

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_SWITCH_PB1000` | 0.0 | BOOL | Selector switch, 1 = on. NO |
| `I_SWITCH_2_PB1000` | 0.1 | BOOL | NC. Only with *Contact 2*: NO (normally open) or NC (normally closed) |
| `I_SWITCH_3_PB1000` | 0.2 | BOOL | NC. Only with *Contact 3*: NO (normally open) or NC (normally closed) |

</details>

**Components you can add.** Each one gets its own free bits. The tag starts with the name you give the component.

| Component | Signals |
|---|---|
| Push button | `I_S1_PB1000`: NO<br>`Q_LED_S1_PB1000`: Illumination |
| Lamp | `Q_LED_H1_PB1000` |
| 2-position switch | `I_S1_PB1000`: 1 = right position |
| 3-position switch | `I_S1_1_PB1000`: 1 = left position<br>`I_S1_2_PB1000`: 1 = right position |
| E-STOP | `I_ES1_OK_PB1000`: NC, signal to PLC<br>`Q_LED_ES1_PB1000`: LED in the head, independent of the contact |
| LCD display | `Q_D1_PB1000`: Value on the display |

### Details

An edited box takes 4 B of inputs and 2 B of outputs, whatever is on it. With a third contact on an element it takes 6 B of inputs.

<details>
<summary><b>All settings (16)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Element | START (green) | START (green); STOP (red); RESET (blue); E-STOP (latching); 0/1 switch; Own set of elements |
| Button action | momentary, on while pressed | momentary, on while pressed; latching, stays pressed |
| Button shape | raised | raised; flush, goes into the collar |
| Contact 1 | default | default; NO (normally open); NC (normally closed) |
| Contact 2 | none | none; NO (normally open); NC (normally closed) |
| Contact 3 | none | none; NO (normally open); NC (normally closed) |
| Contact 1 | NC, signal to PLC | NC, signal to PLC; NO, signal to PLC |
| Contact 2 | none | none; NC, signal to PLC; NO, signal to PLC |
| Contact 3 | none | none; NO, signal to PLC |
| Safety zone (E-STOP) | – |  |
| Mounting height | 1 m | 0.2–6 m |
| Mounting | on its own post | on its own post; on the conveyor, at a right angle; on the side of the conveyor; flat along the conveyor, buttons facing up |
| Transport height | 0.8 m | 0–6 m |
| Side | 1 | -1–1 |
| Width | 0.1 m | 0.08–0.8 m |
| Height | 0.13 m | 0.08–0.8 m |

</details>

↑ Top · [All devices](../devices.md)

## Signal tower

<img src="../img/tower.webp" width="420" alt="Signal tower">

A signal tower with up to five lights and a buzzer.

### What you can do

- Choose the lights. Each one keeps its address, even when others are switched off.
- Show the state of the line: running, warning, fault.

**Simulate fault:** No effect in this version.

### Signals

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_LED_RED_TL1000` | 0.0 | BOOL | Red light. Only with *Red* |
| `Q_LED_YEL_TL1000` | 0.1 | BOOL | Yellow light. Only with *Yellow* |
| `Q_LED_GRN_TL1000` | 0.2 | BOOL | Green light. Only with *Green* |
| `Q_LED_BLU_TL1000` | 0.3 | BOOL | Blue light. Only with *Blue* |
| `Q_LED_WHT_TL1000` | 0.4 | BOOL | White light. Only with *White* |
| `Q_HORN_TL1000` | 0.5 | BOOL | Buzzer. Only with *Buzzer* |

<details>
<summary><b>All settings (7)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Mounting height | 1.6 m | 0–4 m |
| Red | on | on, off |
| Yellow | on | on, off |
| Green | on | on, off |
| Blue | off | on, off |
| White | off | on, off |
| Buzzer | off | on, off |

</details>

↑ Top · [All devices](../devices.md)

## LCD display

<img src="../img/display.webp" width="420" alt="LCD display">

An LCD screen with a value from the PLC: a number, bit, time, date or text in IEC 61131-3 notation.

### What you can do

- Choose the data type, notation, caption and unit.
- Show items per shift, weight, cycle time, a step number or a message.
- Choose what text that is too long does: scroll, shrink or get cut off.

**Simulate fault:** No effect in this version.

### Signals

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_VAL_DISP1000` | 0–1 | INT | Value to show |
| `Q_VAL_DISP1000` | 0.0 | BOOL | Value to show. Only with *Data type*: BOOL |
| `Q_TOD_DISP1000` | 2–5 | TOD | Time of day to show, milliseconds since midnight. Only with *Data type*: DT |

### Details

STRING text arrives as separate CHAR tags, one per character, and DT as two tags: DATE and TOD. 64-bit types (LREAL, LINT, LWORD) cannot be passed. Convert them to REAL or DINT in the PLC. You can add the same display to a control box or a cabinet door in the panel editor.

<details>
<summary><b>All settings (13)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Description | Counter | text |
| Data type | INT | BOOL; SINT; INT; DINT; USINT; UINT; UDINT; BYTE; WORD; DWORD; REAL; TIME; DATE; TOD; DT; CHAR; STRING |
| Text length | 20 | 1–80 |
| Value format | standard for the type | standard for the type; decimal; hexadecimal (16#); octal (8#); binary (2#); exponential; 1 or 0; own texts; clock style, without T# and D# |
| Decimal places | 2 | 0–6 |
| Text for 1 | ON | text |
| Text for 0 | OFF | text |
| Unit | – | text |
| Visible characters | 8 | 4–24 |
| When the text does not fit | scrolls in a loop | scrolls in a loop; scrolls back and forth; the type gets smaller; only the beginning shows |
| Scrolling speed | 4 zn./s | 1–20 zn./s |
| Illumination | blue, light characters | blue, light characters; white, dark characters; green, dark characters; black, light characters |
| Mounting height | 1.5 m | 0.2–4 m |

</details>

↑ Top · [All devices](../devices.md)
