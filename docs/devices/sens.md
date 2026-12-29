# Sensors

[← All devices](../devices.md)

- [Photo eye](#photo-eye)
- [Sensor between rollers](#sensor-between-rollers)
- [Inductive sensor](#inductive-sensor)
- [Capacitive sensor](#capacitive-sensor)
- [Roller lever limit switch](#roller-lever-limit-switch)
- [Barcode scanner](#barcode-scanner)
- [Labeller](#labeller)
- [Dynamic scale](#dynamic-scale)
- [Dimensioning gate](#dimensioning-gate)
- [Encoder](#encoder)

## Photo eye

<img src="../img/eye.webp" width="420" alt="Photo eye">

Detects goods passing by. You place it anywhere on a conveyor, and it takes its width, height and name from it.

### What you can do

- Choose retro-reflective, through-beam or diffuse operation.
- Choose whether 1 means goods or a clear path. By default a retro-reflective one gives 1 when the path is clear, and the others give 1 when they see goods.
- Set the beam height. At the default 80 mm it sees the load but not an empty tray; to detect the tray, go below 50 mm.
- Add switch-on and switch-off delays.

**Simulate fault:** Dirty optics: the beam counts as interrupted.

### Signals

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_PE1000` | 0.0 | BOOL | Photo eye output. The *Output* setting decides whether 1 means goods or a clear path. 0 = goods, 1 = path clear |

<details>
<summary><b>All settings (11)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Housing size | medium | medium; miniature; small; other |
| Operating principle | retro-reflective with reflector | retro-reflective with reflector; through-beam, transmitter–receiver; diffuse |
| Distance (width) | 0.6 m | 0.2–8 m |
| Transport height | 0.8 m | 0–6 m |
| Beam above transport level | 0.08 m | 0.01–2 m |
| Head position | upright | upright; lying flat (90°) |
| Range (diffuse) | 0.4 m | 0.05–4 m |
| Head on side | left | left; right |
| Output | 1 = path clear | 1 = object detected; 1 = path clear |
| On delay | 0 ms | 0–5000 ms |
| Off delay | 0 ms | 0–5000 ms |

</details>

↑ Top · [All devices](../devices.md)

## Sensor between rollers

<img src="../img/irts.webp" width="420" alt="Sensor between rollers">

A sensor between two rollers next to the side frame. It looks up from below, so it detects the bottom of the goods, including an empty tray.

### What you can do

- Place it on a straight, curved, accumulating, gravity or angled roller conveyor or on a turntable. It snaps to the nearest gap between rollers.
- Drag it across the conveyor to place several sensors side by side in one gap. At the frame it sees the whole gap, away from it only what is above it.
- Turn it by 180° to move it to the other side frame. On conveyors with O-rings it always stands on the side without them.
- Choose whether 1 means goods or a clear path.
- Add switch-on and switch-off delays.
- It does not fit on belt conveyors, flexible conveyors or conveyors with angled rollers.

**Simulate fault:** Dirty window: the sensor reports goods all the time.

### Signals

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_PE1000` | 0.0 | BOOL | Sensor output. The *Output* setting decides whether 1 means goods or a clear path. 1 = goods, 0 = path clear |

<details>
<summary><b>All settings (6)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Across, from the frame (0 = at the frame) | 0 m | 0–2.5 m |
| Output | 1 = object detected | 1 = object detected; 1 = path clear |
| On delay | 0 ms | 0–5000 ms |
| Off delay | 0 ms | 0–5000 ms |
| Width | 0.6 m | 0.2–2.5 m |
| Transport height | 0.8 m | 0–6 m |

</details>

↑ Top · [All devices](../devices.md)

## Inductive sensor

<img src="../img/ind.webp" width="420" alt="Inductive sensor">

Sees only steel, a few millimetres in front of its face. Mounted from below, it detects a steel tote or a steel pallet; mounted at the side, the retracted plate of a pusher.

### What you can do

- Place it from below between the rollers or at the side of the frame. On a conveyor without gaps between rollers it goes to the side by itself.
- Drag it across the conveyor to place several sensors side by side in one gap. Each sees only what is above it.
- Choose the housing: M12, M18, M30 or a 40 × 40 mm cube. A larger one has a longer range.
- Choose whether 1 means an object or a clear path.
- Set the material of a tote or a pallet to steel in the goods source. Cardboard, plastic and wood stay invisible.
- It also sees a raised stopper or stop blade when it stands right under or next to it.

**Simulate fault:** The sensor sees nothing.

### Signals

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_IND1000` | 0.0 | BOOL | Sensor output. The *Output* setting decides whether 1 means an object or a clear path |

<details>
<summary><b>All settings (10)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Housing and range | M18, 8 mm | M12, 4 mm; M18, 8 mm; M30, 15 mm; 40 × 40 cube, 20 mm |
| Place | from below, between rollers | from below, between rollers; from the side |
| Across, from the centre line | 0 m | -1.25–1.25 m |
| Head on side | left | left; right |
| Face above transport level | 0.08 m | 0.02–1 m |
| Output | 1 = object detected | 1 = object detected; 1 = path clear |
| On delay | 0 ms | 0–5000 ms |
| Off delay | 0 ms | 0–5000 ms |
| Distance (width) | 0.6 m | 0.2–8 m |
| Transport height | 0.8 m | 0–6 m |

</details>

↑ Top · [All devices](../devices.md)

## Capacitive sensor

<img src="../img/cap.webp" width="420" alt="Capacitive sensor">

Sees any material close to its face: cardboard, plastic, wood and metal. Mounted from below, it detects the bottom of the goods.

### What you can do

- Place it from below between the rollers or at the side of the frame. On a conveyor without gaps between rollers it goes to the side by itself.
- Drag it across the conveyor to place several sensors side by side in one gap. Each sees only what is above it.
- Choose the M18 or M30 housing. The larger one has a longer range.
- Choose whether 1 means an object or a clear path.
- Add switch-on and switch-off delays.

**Simulate fault:** The sensor sees nothing.

### Signals

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_CAP1000` | 0.0 | BOOL | Sensor output. The *Output* setting decides whether 1 means an object or a clear path |

<details>
<summary><b>All settings (10)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Housing and range | M30, 20 mm | M18, 8 mm; M30, 20 mm |
| Place | from below, between rollers | from below, between rollers; from the side |
| Across, from the centre line | 0 m | -1.25–1.25 m |
| Head on side | left | left; right |
| Face above transport level | 0.08 m | 0.02–1 m |
| Output | 1 = object detected | 1 = object detected; 1 = path clear |
| On delay | 0 ms | 0–5000 ms |
| Off delay | 0 ms | 0–5000 ms |
| Distance (width) | 0.6 m | 0.2–8 m |
| Transport height | 0.8 m | 0–6 m |

</details>

↑ Top · [All devices](../devices.md)

## Roller lever limit switch

<img src="../img/limit.webp" width="420" alt="Roller lever limit switch">

A mechanical switch. Goods or a moving machine part press the roller and tilt the lever.

### What you can do

- Place it from below between the rollers, where the bottom of the goods presses it, or at the side of the frame.
- Drag it across the conveyor to place several sensors side by side in one gap. Each sees only what is above it.
- Set how far the side lever reaches over the track. It must reach the side of the goods.
- Choose whether 1 means pressed or released.

**Simulate fault:** The contact does not switch.

### Signals

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_LS1000` | 0.0 | BOOL | Switch contact. The *Output* setting decides whether 1 means pressed or released |

<details>
<summary><b>All settings (10)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Place | from below, between rollers | from below, between rollers; from the side |
| Across, from the centre line | 0 m | -1.25–1.25 m |
| Head on side | left | left; right |
| Lever above transport level | 0.08 m | 0.02–1 m |
| Lever reach over the track | 0.1 m | 0–0.6 m |
| Output | 1 = object detected | 1 = object detected; 1 = path clear |
| On delay | 0 ms | 0–5000 ms |
| Off delay | 0 ms | 0–5000 ms |
| Distance (width) | 0.6 m | 0.2–8 m |
| Transport height | 0.8 m | 0–6 m |

</details>

↑ Top · [All devices](../devices.md)

## Barcode scanner

| Laser, short range (from the side) | Laser, long range (from the side) | Camera with illuminator (from the top) | Small camera | Multi-side tunnel |
|---|---|---|---|---|
| <img src="../img/scanner-clv6xx.webp" width="260" alt="Laser, short range (from the side)"> | <img src="../img/scanner-clv65x.webp" width="260" alt="Laser, long range (from the side)"> | <img src="../img/scanner-dataman.webp" width="260" alt="Camera with illuminator (from the top)"> | <img src="../img/scanner-lector.webp" width="260" alt="Small camera"> | <img src="../img/scanner-tunel.webp" width="260" alt="Multi-side tunnel"> |

Reads barcodes and text from labels and hands the result over character by character. Five heads are available, each with its own appearance and typical reading side.

### What you can do

- Read the unit number, supplier code or article code from barcodes, label text with a camera, codes of the parts in a tote, or the tray code.
- Trigger the reading with its own photo eye or from the PLC.
- Put a scanner reading from the side on its own post or bolt it to the conveyor.
- Read a fixed number of characters. A code of a different length gives NoRead or is cut off.
- Add a share of random NoReads, or damage labels in the goods source.

**Simulate fault:** Every reading fails; with the layout without acknowledgement RDY drops as well, and with the illuminated camera TRIG_RDY drops and no results arrive.

### Signals

<details open>
<summary><b>Signals: Laser, short range (from the side) / Laser, long range (from the side) / Small camera / Multi-side tunnel</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_TRIG_BCR1000` | 1.0 | BOOL | Reading trigger. 1 = reading gate open. Only with *Triggering*: Trigger bit from the PLC |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_PE_BCR1000` | 0.2 | BOOL | Object in the reading field |
| `I_TOGGLE_BCR1000` | 0.7 | BOOL | New result. Toggles after every read |
| `I_RDY_BCR1000` | 1.0 | BOOL | Ready: powered and without a fault |
| `I_GOOD_READ_BCR1000` | 1.2 | BOOL | The last read succeeded |
| `I_NO_READ_BCR1000` | 1.3 | BOOL | The last read failed |
| `I_HB_BCR1000` | 2.2 | BOOL | Heartbeat. Toggles every 1 s |
| `I_CNT_BCR1000` | 3 | BYTE | Counter. +1 after every result, returns to 0 after 255 |
| `I_LEN_LO_BCR1000` | 5 | BYTE | Number of characters, low byte |
| `I_LEN_HI_BCR1000` | 6 | BYTE | Number of characters, high byte |
| `I_DATA_BCR1000` | 7–33 | CHAR[27] | Result. Code characters, unused = 16#00 |

</details>

<details>
<summary><b>Signals: Camera with illuminator (from the top)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_TRIG_EN_BCR1000` | 0.0 | BOOL | Enables triggering. Only with *Triggering*: Trigger bit from the PLC |
| `Q_TRIG_BCR1000` | 0.1 | BOOL | Reading trigger. Hold at 1 until TriggerAck arrives. Only with *Triggering*: Trigger bit from the PLC |
| `Q_BUF_EN_BCR1000` | 1.0 | BOOL | 1 = queue results until acknowledged |
| `Q_RES_ACK_BCR1000` | 1.1 | BOOL | Acknowledges receipt of the result |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_TRIG_RDY_BCR1000` | 0.0 | BOOL | Ready for the next trigger |
| `I_TRIG_ACK_BCR1000` | 0.1 | BOOL | Confirms the trigger; drops when TRIG returns to 0 |
| `I_TRIG_MISS_BCR1000` | 0.3 | BOOL | A trigger came when the reader was not ready |
| `I_TRIG_ID_BCR1000` | 1–2 | WORD | Number of the last trigger |
| `I_DECODING_BCR1000` | 3.0 | BOOL | Image is being processed |
| `I_DEC_DONE_BCR1000` | 3.1 | BOOL | New result. Toggles after every result |
| `I_BUF_OVR_BCR1000` | 3.2 | BOOL | Result queue is full, results are being lost |
| `I_RES_AVAIL_BCR1000` | 3.3 | BOOL | A result is waiting for ResultsAck |
| `I_NO_READ_BCR1000` | 3.4 | BOOL | The last read failed. Simulator addition: 1 = no read, goes off together with ResultsAvailable |
| `I_CNT_BCR1000` | 5 | BYTE | Counter. Simulator extra: +1 after every result, returns to 0 after 255 |
| `I_RES_ID_BCR1000` | 6–7 | WORD | Number of the trigger the result belongs to |
| `I_RES_CODE_BCR1000` | 8–9 | WORD | Bit 0: 1 = read, 0 = no read |
| `I_LEN_BCR1000` | 12–13 | INT | Number of characters |
| `I_DATA_BCR1000` | 14–45 | CHAR[32] | Result. Code characters, unused = 16#00 |

</details>

### Details

**Number of characters.** 0 means any length. If you enter 10, the PLC gets exactly 10 bytes, one per character. The length covers the whole result, including semicolons. If the code does not fit into the chosen module, the scanner takes a larger one.

**Laser range.** It depends on the code module, the width of the narrowest bar. With a 0.5 mm module, as on the labels in the program, the short-range laser reads up to 0.285 m and the long-range laser up to 1.2 m. These values are typical of such scanners. On a small face or with a long code the module shrinks and so does the range. The distance runs from the window to the labelled face. The minimum reading distance is not checked.

**On-delay and off-delay.** Reading starts only after the on-delay. After a read, GoodRead and NoRead stay on for the off-delay; in the camera with illuminator so does ResultsAvailable when buffering is off. The code characters stay until the next read.

**No read.** The scanner writes the text NoRead into the character bytes, sets the length to 6 and switches on the NoRead bit. With its own photo eye this happens as soon as the goods are scanned; with a PLC trigger, when the trigger ends. A module or character count below 6 cuts the text.

**Label condition** decides who can read it. These are simplified rules of the simulator, not manufacturer data:

| Label | Laser (short and long range) | Camera (with illuminator, small, tunnel) |
|---|---|---|
| legible | read | read |
| smudged, creased | NoRead | read |
| torn, missing | NoRead | NoRead |

**Layout without acknowledgement** (both lasers, small camera and tunnel) on PROFINET: 2 B of Ctrl Bits, then a data module of 8 to 128 B with status, read counter, length (low byte first) and characters. Simplifications: there is no output data module and no splitting of long codes, and the counter passes through 0, which the real one skips.

**Layout with acknowledgement** (camera with illuminator) has the modules Acquisition Control and Status, Results Control and Status, Result Data, with trigger acknowledgement and a result queue. It takes one picture per item. User Data, SoftEvent and splitting of long results do not work. The byte order in words is assumed to be as in S7. The counter in byte 5 is an addition of the simulator.

<details>
<summary><b>All settings (19)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Head type | Laser, short range (from the side) | Laser, short range (from the side); Laser, long range (from the side); Camera with illuminator (from the top); Small camera; Multi-side tunnel |
| Conveyor width | 0.6 m | 0.2–8 m |
| Transport height | 0.8 m | 0.1–6 m |
| Reads from | left | top; left; right; all sides |
| Mounting | on its own post | on its own post; on the side of the conveyor |
| Head raised by | 0 m | 0–0.6 m |
| Reading field width | 0.3 m | 0.05–2 m |
| Triggering | own photo eye | own photo eye; Trigger bit from the PLC |
| On-delay | 0.05 s | 0–5 s |
| Result hold time (off-delay, 0 = until the next) | 0.3 s | 0–10 s |
| Laser range | typical, depends on the code | typical, depends on the code; custom; unlimited |
| Reading distance | 0.5 m | 0.05–5 m |
| Laser reads | when the line hits the label | when the line hits the label; when the line hits the labelled face |
| Data | unit number (SSCC or your own) | unit number (SSCC or your own); supplier code; article code (SKU); unit number;supplier code; label text: SKU and supplier (OCR, camera only); codes of the parts in the tote (from the top only); tray code (from the side only) |
| Characters to read (0 = any) | 0 | 0–246 |
| Code of a different length | do not read (NoRead) | do not read (NoRead); read, cut off the excess |
| Input module (5 B header + characters) | 32 bytes: 27 characters | 8 bytes: 3 characters; 16 bytes: 11 characters; 32 bytes: 27 characters; 64 bytes: 59 characters; 128 bytes: 123 characters |
| Result Data module | 32 characters | 16 characters; 32 characters; 64 characters; 128 characters; 246 characters |
| Random NoRead | 0 % | 0–100 % |

</details>

↑ Top · [All devices](../devices.md)

## Labeller

<img src="../img/labeler.webp" width="420" alt="Labeller">

A labeller next to the conveyor. It labels goods from the top, from the left or from the right. It applies ready-made labels from a roll, or prints them with content sent by the PLC. The applied label stays on the goods, and scanners read it.

### What you can do

- Choose a small label with a barcode only or a logistics label with supplier data, as in the goods source.
- Choose labels from a roll with your own code pattern, or printed labels whose characters come from the PLC.
- Start it with its own photo eye, which places the label at the set distance from the front, or with the APPLY bit.
- Practise a missing label, a missed item, an empty roll and rejected data.
- Switch it to applying from the left or from the right.

**Simulate fault:** The pad returns, auto mode ends, and ERR_ID stays 32 until reset.

### Signals

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_APPLY_LBL1000` | 0.0 | BOOL | Edge: apply the prepared label. Only with *Triggering*: Apply bit from the PLC |
| `Q_PRINT_LBL1000` | 0.1 | BOOL | Edge: print a label with the given content. Only with *Labels*: printed, content from the PLC |
| `Q_EN_LBL1000` | 0.2 | BOOL | 1 = auto mode may be started, 0 = stops it |
| `Q_RST_LBL1000` | 0.3 | BOOL | Edge resets the error and discards the printed label |
| `Q_CODE_LBL1000` | 34–65 | CHAR[32] | Barcode content, unused characters = 16#00. Only with *Labels*: printed, content from the PLC |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_RDY_LBL1000` | 0.0 | BOOL | A label is waiting on the pad, ready to apply |
| `I_BUSY_LBL1000` | 0.1 | BOOL | Printing, feeding or applying |
| `I_DONE_LBL1000` | 0.2 | BOOL | The label is on the goods. Stays on for at least 100 ms |
| `I_LBL1000` | 0.3 | BOOL | A label is on the pad |
| `I_PE_LBL1000` | 0.4 | BOOL | Goods are at the pad |
| `I_LOW_LBL1000` | 0.5 | BOOL | The roll is running low |
| `I_EMPTY_LBL1000` | 0.6 | BOOL | The stock has run out. The roll is empty |
| `I_ERR_LBL1000` | 0.7 | BOOL | The machine is stopped, reset the error |
| `I_HOME_POS_LBL1000` | 1.0 | BOOL | The pad is retracted, goods can pass |
| `I_AUTO_LBL1000` | 1.1 | BOOL | Selector switch. Auto mode is on |
| `I_WARN_LBL1000` | 1.2 | BOOL | The roll is running low or a command was rejected |
| `I_CNT_LBL1000` | 3 | BYTE | Counter. +1 after every applied label, returns to 0 after 255 |
| `I_ERR_ID_LBL1000` | 4–5 | INT | Cause of the error or warning, 0 = none |

### Details

**Auto mode.** The machine applies labels only in auto mode. The PLC gives permission with EN, and the operator presses AUTO on the control box. STOP or removing EN ends auto mode. A setting lets the PLC permission alone start it.

**Signal tower.** Green flashing: ready, not in auto. Green steady: auto. Yellow: labels are running low or a command was rejected (codes 2, 5, 6). Red: an error. The machine stays stopped until RST from the PLC or the RESET button on the control box clears it, then auto must be started again.

**Printing from the PLC.** Write the characters to CODE, one per byte, and end a shorter text with 16#00. A logistics label also takes SUP and SKU. Then set PRINT. The label is printed, RDY switches on, and APPLY sticks it on the goods. DONE confirms it and stays on until APPLY returns to 0.

**Label position.** The built-in photocell puts the label in the centre of the top. On a side, a small label starts at 12% of the length from the front, and a logistics label is centred. For a side label the pad moves to half the height of the goods by itself. With a trigger from the PLC, the moment APPLY switches on sets the position along the goods.

**Existing labels.** The new label goes on top. Other sides of the goods keep their old labels, so a scanner from the side still reads the old code.

| ERR_ID | Meaning |
|---|---|
| 1 | the label roll is empty |
| 2 | apply command without a ready label |
| 3 | the pad did not reach any goods |
| 4 | a label cannot be applied here |
| 5 | no code to print or invalid characters |
| 6 | new data while the previous label is waiting |
| 32 | labeller fault |

<details>
<summary><b>All settings (19)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Applies from | top | top; left side; right side |
| Labels | ready-made, from a roll | ready-made, from a roll; printed, content from the PLC |
| Label type | small: unit number only | small: unit number only; logistic: unit number, supplier and article |
| Label quality | always perfect | always perfect; random, some damaged |
| Share of damaged labels | 10 % | 0–100 % |
| Unit number pattern | 590{n:7} | {n:7} counter, {r:4} random digits, {sup}, {sku}, {sscc} SSCC number |
| Supplier codes | DST-1001; DST-2044; DST-3170 | Separate with semicolons |
| Articles (SKU) | SKU-100; SKU-200; SKU-300 | Separate with semicolons |
| Space for the code from the PLC | 32 characters | 16 characters; 32 characters; 60 characters |
| Auto mode is started by | button on the machine, with PLC permission | button on the machine, with PLC permission; PLC permission alone |
| Triggering | own photo eye | own photo eye; Apply bit from the PLC |
| From the front of the goods to the label centre (0 = standard) | 0 m | 0–2 m |
| Pad speed | 1 m/s | 0.1–2 m/s |
| Labels on the roll (0 = endless) | 1000 | 0–20000 |
| Warning when remaining | 50 | 0–5000 |
| Clearance under the pad | 0.6 m | 0.15–1.5 m |
| Machine on the side | left | left; right |
| Conveyor width | 0.6 m | 0.2–2.5 m |
| Transport height | 0.8 m | 0.1–6 m |

</details>

↑ Top · [All devices](../devices.md)

## Dynamic scale

<img src="../img/scale.webp" width="420" alt="Dynamic scale">

A conveyor that weighs goods as they pass and compares the result with two limits.

### What you can do

- Set the limits, measuring time and uncertainty.
- Tare from the PLC or with the TARE button on the panel, for example with an empty tray. The RESET button clears a drive fault.
- Read the last result, the tare and the last five measurements on the panel.
- Continue the side guides of the conveyor at the infeed or outfeed. The scale has none of its own.
- Receive the weight as digits or as a DINT number.
- Choose one of the drives below. The program assigns the matching signals and address size. A basic inverter has a few settings, an advanced one also has speed limits, an S-curve, a current limit, a brake and automatic fault reset.
- Make sure items pass one at a time; with two side by side or in a row there is no measurement. A stack is weighed as a whole.

**Simulate fault:** The result is 5 kg too high, and the drive stops with a fault.

### Signals

#### Signals of the device

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_TARE_SCALE1000` | 0.0 | BOOL | Edge: stores the current weight as zero |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_STABLE_SCALE1000` | 0.0 | BOOL | The item is completely on the scale and has been measured |
| `I_UNDER_SCALE1000` | 0.1 | BOOL | Below the lower limit |
| `I_WT_OK_SCALE1000` | 0.2 | BOOL | Within the limits |
| `I_OVER_SCALE1000` | 0.3 | BOOL | Above the upper limit |
| `I_CNT_SCALE1000` | 3 | BYTE | Counter. +1 after every measurement, returns to 0 after 255 |
| `I_WT_SCALE1000` | 4–7 | DINT | Weight [g]. Only with *Result for the PLC*: number (INT or DINT) |
| `I_WT_SIGN_SCALE1000` | 16 | CHAR | Sign of the weight. + or −. Only with *Result for the PLC*: digits: 1 byte = 1 character |
| `I_WT_SCALE1000` | 17–23 | CHAR[7] | Weight. Weight digits [g], highest first, with leading zeros. Only with *Result for the PLC*: digits: 1 byte = 1 character |

#### Signals of the drive

The default is *Basic inverter, terminal control (BOOL)*. Open another one to see its signals.

<details open>
<summary><b>Basic inverter, terminal control (BOOL)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_FWD_SCALE1000` | 2.0 | BOOL | Runs forward as long as the bit is 1 |
| `Q_REV_SCALE1000` | 2.1 | BOOL | Runs in reverse. Both directions at once mean stop. Only with *Reversing operation* |
| `Q_RST_SCALE1000` | 2.2 | BOOL | Edge resets the fault |
| `Q_FAST_SCALE1000` | 2.3 | BOOL | Selects the speed. 0 = slow speed, 1 = 100%. Only with *Control from the PLC*: start, FAST/SLOW |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_RDY_SCALE1000` | 8.0 | BOOL | Ready: powered and without a fault |
| `I_FLT_SCALE1000` | 8.2 | BOOL | Fault: the drive is switched off |

</details>

<details>
<summary><b>Basic inverter (start, speed, status)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_RUN_SCALE1000` | 2.0 | BOOL | Runs the drive forward as long as the bit is 1 |
| `Q_REV_SCALE1000` | 2.1 | BOOL | Runs in reverse. Both directions at once mean stop. Only with *Reversing operation* |
| `Q_RST_SCALE1000` | 2.2 | BOOL | Edge resets the fault |
| `Q_SPD_SP_SCALE1000` | 4–5 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_RDY_SCALE1000` | 8.0 | BOOL | Ready: powered and without a fault |
| `I_RUN_FB_SCALE1000` | 8.1 | BOOL | Running feedback. The drive is turning |
| `I_FLT_SCALE1000` | 8.2 | BOOL | Fault: the drive is switched off |
| `I_AT_SPD_SCALE1000` | 8.3 | BOOL | The set speed has been reached |
| `I_SPD_ACT_SCALE1000` | 10–11 | INT | Actual speed. 16384 = 100% |

</details>

<details>
<summary><b>Advanced inverter (start, speed, status)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_RUN_SCALE1000` | 2.0 | BOOL | Runs the drive forward as long as the bit is 1 |
| `Q_REV_SCALE1000` | 2.1 | BOOL | Runs in reverse. Both directions at once mean stop. Only with *Reversing operation* |
| `Q_RST_SCALE1000` | 2.2 | BOOL | Edge resets the fault |
| `Q_SPD_SP_SCALE1000` | 4–5 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_RDY_SCALE1000` | 8.0 | BOOL | Ready: powered and without a fault |
| `I_RUN_FB_SCALE1000` | 8.1 | BOOL | Running feedback. The drive is turning |
| `I_FLT_SCALE1000` | 8.2 | BOOL | Fault: the drive is switched off |
| `I_AT_SPD_SCALE1000` | 8.3 | BOOL | The set speed has been reached |
| `I_WARN_SCALE1000` | 8.4 | BOOL | 1 = the motor is overheating, but the drive still runs |
| `I_SPD_ACT_SCALE1000` | 10–11 | INT | Actual speed. 16384 = 100% |

</details>

<details>
<summary><b>Advanced inverter, drive profile bits (telegram 1)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_STW1_SCALE1000` | 2–3 | WORD | Control word: 16#047E, then 16#047F. Only with *Control bits in the PLC*: one word (WORD) |
| `Q_PLC_CTRL_SCALE1000` | 2.2 | BOOL | Bit 10. 1 = the drive follows the PLC. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_DIR_REV_SCALE1000` | 2.3 | BOOL | Bit 11. 1 = runs backwards. Only with *Reversing operation* |
| `Q_ON_SCALE1000` | 3.0 | BOOL | Bit 0. 1 = switches the drive on, 0 = brakes and switches it off. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_COAST_SCALE1000` | 3.1 | BOOL | Bit 1. 0 = cuts off the motor at once. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_QSTOP_SCALE1000` | 3.2 | BOOL | Bit 2. 0 = fastest braking. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_OP_EN_SCALE1000` | 3.3 | BOOL | Bit 3. 1 = the motor may turn. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RAMP_EN_SCALE1000` | 3.4 | BOOL | Bit 4. 0 = the speed drops to zero at once, without a ramp. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RAMP_RUN_SCALE1000` | 3.5 | BOOL | Bit 5. 0 = the speed stays as it is now. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_SP_EN_SCALE1000` | 3.6 | BOOL | Bit 6. 0 = the setpoint counts as zero and the drive slows down on the ramp. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RST_SCALE1000` | 3.7 | BOOL | Bit 7. A change from 0 to 1 resets the fault. Only with *Control bits in the PLC*: separate named signals |
| `Q_SPD_SP_SCALE1000` | 4–5 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_SPD_OK_SCALE1000` | 8.0 | BOOL | Bit 8. 1 = the speed is within 10% of the setpoint. Only with *Control bits in the PLC*: separate named signals |
| `I_ZSW1_SCALE1000` | 8–9 | WORD | Bit 3 fault, bit 7 warning. Only with *Control bits in the PLC*: one word (WORD) |
| `I_CTRL_REQ_SCALE1000` | 8.1 | BOOL | Bit 9. 1 = the drive expects control from the PLC. Only with *Control bits in the PLC*: separate named signals |
| `I_AT_SPD_SCALE1000` | 8.2 | BOOL | Bit 10. 1 = the set speed has been reached. Only with *Control bits in the PLC*: separate named signals |
| `I_CURR_OK_SCALE1000` | 8.3 | BOOL | Bit 11. 0 = the drive has reached its current limit. Only with *Control bits in the PLC*: separate named signals |
| `I_MTR_OK_SCALE1000` | 8.5 | BOOL | Bit 13. 0 = the motor is too hot. Only with *Control bits in the PLC*: separate named signals |
| `I_FWD_FB_SCALE1000` | 8.6 | BOOL | Bit 14. 1 = running forwards or stopped. Only with *Control bits in the PLC*: separate named signals |
| `I_INV_OK_SCALE1000` | 8.7 | BOOL | Bit 15. 1 = the inverter is not overloaded. Always 1 in the simulation. Only with *Control bits in the PLC*: separate named signals |
| `I_RDY_ON_SCALE1000` | 9.0 | BOOL | Bit 0. 1 = can be switched on: powered, no fault and not inhibited. Only with *Control bits in the PLC*: separate named signals |
| `I_ON_STS_SCALE1000` | 9.1 | BOOL | Bit 1. 1 = switched on by bit 0. Only with *Control bits in the PLC*: separate named signals |
| `I_RUN_FB_SCALE1000` | 9.2 | BOOL | Bit 2. 1 = the drive runs and follows the speed setpoint. Only with *Control bits in the PLC*: separate named signals |
| `I_FLT_SCALE1000` | 9.3 | BOOL | Bit 3. 1 = fault, the drive stands still. Control bit 7 resets it. Only with *Control bits in the PLC*: separate named signals |
| `I_NO_COAST_SCALE1000` | 9.4 | BOOL | Bit 4. 0 = the motor is cut off by control bit 1. Only with *Control bits in the PLC*: separate named signals |
| `I_NO_QSTOP_SCALE1000` | 9.5 | BOOL | Bit 5. 0 = the quick stop from control bit 2 is active. Only with *Control bits in the PLC*: separate named signals |
| `I_ON_INH_SCALE1000` | 9.6 | BOOL | Bit 6. 1 = cannot be switched on until control bit 0 returns to 0. Only with *Control bits in the PLC*: separate named signals |
| `I_WARN_SCALE1000` | 9.7 | BOOL | Bit 7. 1 = the motor is overheating, but the drive still runs. Only with *Control bits in the PLC*: separate named signals |
| `I_SPD_ACT_SCALE1000` | 10–11 | INT | Actual speed. 16384 = 100% |

</details>

<details>
<summary><b>Advanced inverter, profile bits and motor current</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_STW_SCALE1000` | 2–3 | WORD | Control word: 16#047E, then 16#047F. Only with *Control bits in the PLC*: one word (WORD) |
| `Q_PLC_CTRL_SCALE1000` | 2.2 | BOOL | Bit 10. 1 = the drive follows the PLC. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_DIR_REV_SCALE1000` | 2.4 | BOOL | Bit 12. 1 = runs backwards. Only with *Reversing operation* |
| `Q_ON_SCALE1000` | 3.0 | BOOL | Bit 0. 1 = switches the drive on, 0 = brakes and switches it off. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_COAST_SCALE1000` | 3.1 | BOOL | Bit 1. 0 = cuts off the motor at once. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_QSTOP_SCALE1000` | 3.2 | BOOL | Bit 2. 0 = fastest braking. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_OP_EN_SCALE1000` | 3.3 | BOOL | Bit 3. 1 = the motor may turn. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RAMP_EN_SCALE1000` | 3.4 | BOOL | Bit 4. 0 = the speed drops to zero at once, without a ramp. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RAMP_RUN_SCALE1000` | 3.5 | BOOL | Bit 5. 0 = the speed stays as it is now. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_SP_EN_SCALE1000` | 3.6 | BOOL | Bit 6. 0 = the setpoint counts as zero and the drive slows down on the ramp. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RST_SCALE1000` | 3.7 | BOOL | Bit 7. A change from 0 to 1 resets the fault. Only with *Control bits in the PLC*: separate named signals |
| `Q_SPD_SP_SCALE1000` | 4–5 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_AT_SPD_SCALE1000` | 8.0 | BOOL | Bit 8. 1 = the set speed has been reached. Only with *Control bits in the PLC*: separate named signals |
| `I_ZSW_SCALE1000` | 8–9 | WORD | Bit 3 fault, bit 7 warning, bit 8 speed reached. Only with *Control bits in the PLC*: one word (WORD) |
| `I_CTRL_REQ_SCALE1000` | 8.1 | BOOL | Bit 9. 1 = the drive expects control from the PLC. Only with *Control bits in the PLC*: separate named signals |
| `I_FWD_FB_SCALE1000` | 8.3 | BOOL | Bit 11. 1 = running forwards. Only with *Control bits in the PLC*: separate named signals |
| `I_REV_FB_SCALE1000` | 8.4 | BOOL | Bit 12. 1 = running backwards. Only with *Control bits in the PLC*: separate named signals |
| `I_RDY_ON_SCALE1000` | 9.0 | BOOL | Bit 0. 1 = can be switched on: powered, no fault and not inhibited. Only with *Control bits in the PLC*: separate named signals |
| `I_ON_STS_SCALE1000` | 9.1 | BOOL | Bit 1. 1 = switched on by bit 0. Only with *Control bits in the PLC*: separate named signals |
| `I_RUN_FB_SCALE1000` | 9.2 | BOOL | Bit 2. 1 = the drive runs and follows the speed setpoint. Only with *Control bits in the PLC*: separate named signals |
| `I_FLT_SCALE1000` | 9.3 | BOOL | Bit 3. 1 = fault, the drive stands still. Control bit 7 resets it. Only with *Control bits in the PLC*: separate named signals |
| `I_NO_COAST_SCALE1000` | 9.4 | BOOL | Bit 4. 0 = the motor is cut off by control bit 1. Only with *Control bits in the PLC*: separate named signals |
| `I_NO_QSTOP_SCALE1000` | 9.5 | BOOL | Bit 5. 0 = the quick stop from control bit 2 is active. Only with *Control bits in the PLC*: separate named signals |
| `I_ON_INH_SCALE1000` | 9.6 | BOOL | Bit 6. 1 = cannot be switched on until control bit 0 returns to 0. Only with *Control bits in the PLC*: separate named signals |
| `I_WARN_SCALE1000` | 9.7 | BOOL | Bit 7. 1 = the motor is overheating, but the drive still runs. Only with *Control bits in the PLC*: separate named signals |
| `I_SPD_ACT_SCALE1000` | 10–11 | INT | Actual speed. 16384 = 100% |
| `I_CURR_ACT_SCALE1000` | 12–13 | INT | Motor current [0,1% In] |

</details>

<details>
<summary><b>Advanced inverter, simple bits and ramp from the PLC</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_PO1_SCALE1000` | 2–3 | WORD | Control: 16#0006 = run, 16#0040 = reset. Only with *Control bits in the PLC*: one word (WORD) |
| `Q_INHIBIT_SCALE1000` | 3.0 | BOOL | Bit 0. 1 = the drive is inhibited. Set 0 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_NO_QSTOP_SCALE1000` | 3.1 | BOOL | Bit 1. 0 = fastest braking. Set 1 to run. Only with *Control bits in the PLC*: separate named signals |
| `Q_RUN_SCALE1000` | 3.2 | BOOL | Bit 2. 1 = runs at the set speed, 0 = brakes on the ramp. Only with *Control bits in the PLC*: separate named signals |
| `Q_RST_SCALE1000` | 3.6 | BOOL | Bit 6. A change from 0 to 1 resets the fault. Only with *Control bits in the PLC*: separate named signals |
| `Q_SPD_SP_SCALE1000` | 4–5 | INT | Speed setpoint. 16384 = 100%, 0 = standstill |
| `Q_RAMP_T_SCALE1000` | 6–7 | INT | Ramp [ms], 0 = from the parameter |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_STATE_SCALE1000` | 8 | BYTE | 2 stopped, 4 running; with a fault 84 overload, 8 motor blocked. Only with *Control bits in the PLC*: separate named signals |
| `I_PI1_SCALE1000` | 8–9 | WORD | Bit 5 fault, bits 8–15 state or fault code. Only with *Control bits in the PLC*: one word (WORD) |
| `I_RUN_FB_SCALE1000` | 9.0 | BOOL | Bit 0. 1 = the drive runs and follows the speed setpoint. Only with *Control bits in the PLC*: separate named signals |
| `I_RDY_SCALE1000` | 9.1 | BOOL | Bit 1. 1 = powered and without a fault. Only with *Control bits in the PLC*: separate named signals |
| `I_PD_OK_SCALE1000` | 9.2 | BOOL | Bit 2. 1 = the drive accepts data from the PLC. Only with *Control bits in the PLC*: separate named signals |
| `I_FLT_SCALE1000` | 9.5 | BOOL | Bit 5. 1 = fault, the drive stands still. Control bit 6 resets it. Only with *Control bits in the PLC*: separate named signals |
| `I_CURR_ACT_SCALE1000` | 10–11 | INT | Motor current [0,1% In] |
| `I_PI3_SCALE1000` | 12–13 | WORD | Reserved, always 0. Only with *Control bits in the PLC*: one word (WORD) |

</details>

<details>
<summary><b>Soft starter (BOOL, also AS-i)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_FWD_SCALE1000` | 2.0 | BOOL | Runs forward as long as the bit is 1 |
| `Q_REV_SCALE1000` | 2.1 | BOOL | Runs in reverse. Both directions at once mean stop. Only with *Reversing operation* |
| `Q_RST_SCALE1000` | 2.2 | BOOL | Edge resets the fault |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_STATE_0_SCALE1000` | 8.0 | BOOL | State_1/State_0: 00 fault, 01 ready |
| `I_STATE_1_SCALE1000` | 8.1 | BOOL | 10 running with warning, 11 running |

</details>

<details>
<summary><b>Contactor / direct on line (BOOL)</b></summary>

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_RUN_SCALE1000` | 2.0 | BOOL | Runs the drive forward as long as the bit is 1 |
| `Q_REV_SCALE1000` | 2.1 | BOOL | Runs in reverse. Both directions at once mean stop. Only with *Reversing operation* |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_MS_OK_SCALE1000` | 8.0 | BOOL | Drops to 0 after an overload. Motor circuit breaker on |

</details>

### Details

As digits, the weight is a sign and 7 digits in grams, highest first, with leading zeros. This layout is our own, because manufacturers use different ones. A tote weighs 2.2 kg empty and a tray 1.5 kg by default.

<details>
<summary><b>All settings (33)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Length | 1 m | 0.3–4 m |
| Width | 0.6 m | 0.2–2 m |
| Transport height | 0.8 m | 0.1–6 m |
| Panel on the side | right | left; right |
| Measuring time | 300 ms | 50–3000 ms |
| Uncertainty (±) | 5 g | 0–500 g |
| Lower limit | 1 kg | 0–1500 kg |
| Upper limit | 10 kg | 0–1500 kg |
| Result for the PLC | digits: 1 byte = 1 character | digits: 1 byte = 1 character; number (INT or DINT) |
| Speed 100% | 0.6 m/s | 0.05–3 m/s |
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
| Support legs | on | on, off |
| Leg bracing | Automatic, by height | Automatic, by height; None; H frame; Truss |

</details>

↑ Top · [All devices](../devices.md)

## Dimensioning gate

<img src="../img/gate.webp" width="420" alt="Dimensioning gate">

A frame around the conveyor with two pairs of light grids. It measures the length, width, height and angle of passing goods and checks the dimensions against limits. The cabinet with the controller and a display with the last result are on the frame.

### What you can do

- Set the largest permitted dimensions, the clearance and the side of the cabinet.
- Place it at the joint of two conveyors: it snaps there, and a 10 mm gap opens between the belts for the beam from below. Between rollers the beam passes without it.
- Measure goods lying askew: length and width are the real sides of the item, and the angle is a separate result.
- Receive results as digits or as INT numbers. The result is ready when the item has left the gate.
- Match the result to the right item further down the line.

**Simulate fault:** PE stays on and every item is reported as too large.

### Signals

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_PE_DIM1000` | 0.0 | BOOL | Object in the gate |
| `I_OK_DIM1000` | 0.1 | BOOL | All dimensions within the limits |
| `I_NOK_DIM1000` | 0.2 | BOOL | At least one dimension too large |
| `I_CNT_DIM1000` | 3 | BYTE | Counter. +1 after every measurement, returns to 0 after 255 |
| `I_LEN_DIM1000` | 4–5 | INT | Length [mm]. Only with *Result for the PLC*: number (INT or DINT) |
| `I_WID_DIM1000` | 6–7 | INT | Width [mm]. Only with *Result for the PLC*: number (INT or DINT) |
| `I_HGT_DIM1000` | 8–9 | INT | Height [mm]. Only with *Result for the PLC*: number (INT or DINT) |
| `I_LEN_DIM1000` | 10–13 | CHAR[4] | Length. Digits [mm], highest first, with leading zeros. Only with *Result for the PLC*: digits: 1 byte = 1 character |
| `I_ANGLE_DIM1000` | 10–11 | INT | Angle of the longer side to the direction of travel [0.1°] from the direction of travel to the longer side, + to the left. Only with *Result for the PLC*: number (INT or DINT) |
| `I_WID_DIM1000` | 14–17 | CHAR[4] | Width. Digits [mm], highest first, with leading zeros. Only with *Result for the PLC*: digits: 1 byte = 1 character |
| `I_HGT_DIM1000` | 18–21 | CHAR[4] | Height. Digits [mm], highest first, with leading zeros. Only with *Result for the PLC*: digits: 1 byte = 1 character |
| `I_ANGLE_SIGN_DIM1000` | 22 | CHAR | Sign of the angle: + to the left, − to the right. + to the left or − to the right. Only with *Result for the PLC*: digits: 1 byte = 1 character |
| `I_ANGLE_DIM1000` | 23–25 | CHAR[3] | Angle of the longer side to the direction of travel. Digits [0.1°] from the direction of travel to the longer side. Only with *Result for the PLC*: digits: 1 byte = 1 character |

### Details

As digits, each dimension has 4 digits in millimetres, highest first, with leading zeros. The length is always the longer side. The angle runs from the direction of travel to that side, from −90.0° to 90.0° in steps of 0.1°: a sign and 3 digits, or an INT number.

<details>
<summary><b>All settings (8)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Conveyor width | 0.6 m | 0.2–8 m |
| Transport height | 0.8 m | 0.1–6 m |
| Clearance | 1 m | 0.3–3 m |
| Max. length | 0.8 m | 0.05–3 m |
| Max. width | 0.6 m | 0.05–3 m |
| Max. height | 0.5 m | 0.05–3 m |
| Cabinet and display on the | left | left; right |
| Result for the PLC | digits: 1 byte = 1 character | digits: 1 byte = 1 character; number (INT or DINT) |

</details>

↑ Top · [All devices](../devices.md)

## Encoder

<img src="../img/enc.webp" width="420" alt="Encoder">

A measuring wheel that measures belt travel. It works like an encoder wired to a counter module: the PLC gets the finished count, not single pulses, so nothing is lost at any belt speed. It hangs under the conveyor, pressed against the returning belt or against a roller, and takes its name from that conveyor. When you place it, it finds a free spot between the legs and the motor.

### What you can do

- Set the number of counts per metre. At 1000, one count is 1 mm.
- Track goods by distance instead of time, so tracking survives a stop of the line.

**Simulate fault:** No effect in this version.

### Signals

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_ENC1000` | 0–3 | DINT | Ready distance count: grows forwards, falls in reverse |

### Details

The count starts at 0 when the simulation is reset. In the program, use only the difference between two counts. The count is a DINT and wraps around from its highest to its lowest value, like a counter module without limits; a DINT difference stays right.

<details>
<summary><b>All settings (3)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Conveyor width | 0.6 m | 0.2–3 m |
| Transport height | 0.8 m | 0.1–6 m |
| Counts per metre (1000 = every 1 mm) | 1000 | 1–10000 |

</details>

↑ Top · [All devices](../devices.md)
