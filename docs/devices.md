# IntraSim PLC — device reference

[← README](../README.md)

Every device available in the public demo: a picture, what it does, its inputs and outputs and its settings. The texts and tables are generated from the program itself and match its “Device guide” window.

## How to read the signal tables

- **Tag** is the name the program gives a signal: direction, abbreviation, device. `Q_RUN_CONV1000` is the start command of conveyor CONV1000. The names here belong to the first device of a type.
- **Place** is counted from the start of the device’s address block: `0.3` is byte 0, bit 3, and `2–3` are two bytes.
- Signals are listed for the default settings. **Only with** names the setting that turns a signal on; its place stays reserved while it is off.
- `CHAR[n]` is text: one character per byte. In the PLC every character is a separate tag.

## [Conveyors](devices/conv.md)

- [Roller conveyor](devices/conv.md#roller-conveyor)
- [Belt conveyor](devices/conv.md#belt-conveyor)
- [Zoned roller conveyor (ZPA)](devices/conv.md#zoned-roller-conveyor-zpa)
- [Belt-driven roller conveyor with sensor zones](devices/conv.md#belt-driven-roller-conveyor-with-sensor-zones)
- [Roller curve](devices/conv.md#roller-curve)
- [Belt curve](devices/conv.md#belt-curve)
- [Roller merge](devices/conv.md#roller-merge)
- [Belt merge](devices/conv.md#belt-merge)
- [Chute / gravity conveyor](devices/conv.md#chute--gravity-conveyor)

## [Sorting](devices/div.md)

- [Angled spur / merge](devices/div.md#angled-spur--merge)
- [SWD – swivel wheel sorter](devices/div.md#swd--swivel-wheel-sorter)
- [SWD in a conveyor](devices/div.md#swd-in-a-conveyor)
- [90° transfer](devices/div.md#90-transfer)
- [90° transfer in a conveyor](devices/div.md#90-transfer-in-a-conveyor)
- [Turntable](devices/div.md#turntable)
- [Pusher](devices/div.md#pusher)
- [Stopper](devices/div.md#stopper)

## [Vertical and storage](devices/axis.md)

- [Vertical lift](devices/axis.md#vertical-lift)
- [Stacker crane with rack (ASRS)](devices/axis.md#stacker-crane-with-rack-asrs)

## [Pallets and robots](devices/pal.md)

- [Pallet roller conveyor](devices/pal.md#pallet-roller-conveyor)
- [Pallet chain conveyor](devices/pal.md#pallet-chain-conveyor)
- [Pallet conveyor for a stacker crane](devices/pal.md#pallet-conveyor-for-a-stacker-crane)
- [Pallet transfer 90°](devices/pal.md#pallet-transfer-90)
- [Pallet turntable](devices/pal.md#pallet-turntable)
- [Pallet lift](devices/pal.md#pallet-lift)
- [Pallet stand](devices/pal.md#pallet-stand)
- [Pallet magazine](devices/pal.md#pallet-magazine)
- [Layer palletizer](devices/pal.md#layer-palletizer)
- [Pallet wrapper](devices/pal.md#pallet-wrapper)
- [Pallet check: weight and contour](devices/pal.md#pallet-check-weight-and-contour)

## [Sensors](devices/sens.md)

- [Photo eye](devices/sens.md#photo-eye)
- [Sensor between rollers](devices/sens.md#sensor-between-rollers)
- [Inductive sensor](devices/sens.md#inductive-sensor)
- [Capacitive sensor](devices/sens.md#capacitive-sensor)
- [Roller lever limit switch](devices/sens.md#roller-lever-limit-switch)
- [Barcode scanner](devices/sens.md#barcode-scanner)
- [Labeller](devices/sens.md#labeller)
- [Dynamic scale](devices/sens.md#dynamic-scale)
- [Dimensioning gate](devices/sens.md#dimensioning-gate)
- [Encoder](devices/sens.md#encoder)

## [Safety](devices/safe.md)

- [Safety pull rope](devices/safe.md#safety-pull-rope)
- [Fence](devices/safe.md#fence)
- [Hinged guard](devices/safe.md#hinged-guard)
- [Safety door](devices/safe.md#safety-door)
- [Fence with conveyor opening](devices/safe.md#fence-with-conveyor-opening)

## [Panels and signals](devices/ctrl.md)

- [Main control cabinet](devices/ctrl.md#main-control-cabinet)
- [Power supply panel](devices/ctrl.md#power-supply-panel)
- [Push-button box](devices/ctrl.md#push-button-box)
- [Signal tower](devices/ctrl.md#signal-tower)
- [LCD display](devices/ctrl.md#lcd-display)

## [Goods](devices/flow.md)

- [Goods source](devices/flow.md#goods-source)
- [Goods exit](devices/flow.md#goods-exit)

## [Surroundings](devices/env.md)

- [Platform](devices/env.md#platform)
- [Stairs](devices/env.md#stairs)
- [Railing](devices/env.md#railing)
