# IntraSim PLC — device reference

This reference is generated from the program itself. It covers the devices available in the public demo. Signals and settings for each device are shown in the program under “Device guide”.

## Conveyors

### Roller conveyor

A powered straight section and the basic building block of a line. Rollers are linked by O-rings from a motor roller or driven by one belt under them.

**What you can do:**
- Change length, width, height and roller pitch, and drag the ends in the hall.
- Turn on skewed rollers: goods move to the left or right guide, faster at a larger angle.
- Choose one of the drives below. The program assigns the matching signals and address size. A basic inverter has a few settings, an advanced one also has speed limits, an S-curve, a current limit, a brake and automatic fault reset. O-rings go with a motor roller, the belt with a geared motor.
- Enable reversing, set the ramp and choose open or closed side guides.
- Link conveyors that meet end to end by chain to one motor (*Shared drive*). The driven ones have no signals of their own, and their addresses stay reserved. The load, a jam or a fault affects the whole group.
- Set the *Permitted load* and see what your program does when the drive overheats, or stop the motor with *Block drive*.
- With a geared motor, choose the *Motor power*. The panel shows the recommended power for the load, the highest load for the chosen motor and the whole calculation.
- Stop the drive from your PLC program when an E-STOP or a safety device trips.

**Simulate fault:** The drive stops and reports a fault in its own way, for example by a bit, a state or a fault code.
### Belt conveyor

A flat belt that carries goods horizontally or up and down between levels.

**What you can do:**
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
### Zoned roller conveyor (ZPA)

A roller conveyor divided into zones, each with its own motor roller. A retro-reflective photo eye stands near the end of each zone, so goods queue up without pushing against each other. The sensor at the outfeed has WAIT in its name (goods wait at the end), and the one at the infeed has FULL (the zone at the infeed is occupied).

**What you can do:**
- Stop the whole conveyor with EN: without it no zone runs.
- Control every zone from the PLC and write the accumulation logic yourself.
- Or leave it to the ZPA card: the zones move goods on their own by their sensors, and the PLC only releases the last one.
- Set the zone length. The number of zones, and with it the number of signals, follows from it.
- Set the permitted load of a zone. A fault clears by itself after 10 s or with RST.

**Simulate fault:** All zones stop and every zone fault bit turns on.
### Belt-driven roller conveyor with sensor zones

A long roller conveyor with one belt under all rollers. Each zone has its own pneumatic drive, switched by the sensor you place in it, so goods queue up without pushing against each other and without a PLC program. The sensor at the outfeed has WAIT in its name (goods wait at the end), and the one at the infeed has FULL (the zone at the infeed is occupied).

**What you can do:**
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
### Roller curve

A curve with tapered rollers that turns goods without changing their orientation on the conveyor.

**What you can do:**
- Set the angle from 15° to 180°, the radius and the direction.
- Choose one of the drives below. The program assigns the matching signals and address size. A basic inverter has a few settings, an advanced one also has speed limits, an S-curve, a current limit, a brake and automatic fault reset.
- Set the *Permitted load* and see what your program does when the drive overheats, or stop the motor with *Block drive*.
- With a geared motor, choose the *Motor power*. The panel shows the recommended power for the load, the highest load for the chosen motor and the whole calculation.
- Stop the drive from your PLC program when an E-STOP or a safety device trips.

**Simulate fault:** The drive stops and reports a fault in its own way, for example by a bit, a state or a fault code.
### Belt curve

A belt that runs around a curve on tapered pulleys. Goods stay in one place on the belt and turn with it, so small cartons and trays pass it steadily.

**What you can do:**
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
### Roller merge

A wide roller bed that collects items arriving next to each other and steers them to a narrower conveyor. The frame narrows from the infeed to the exit, so each roller is shorter than the one before. The rollers are skewed and pull every item sideways while it moves on.

**What you can do:**
- Set the infeed width and the exit width, and place the exit in the centre, on the left or on the right.
- Choose how many conveyors feed it. They snap side by side, and the next conveyor snaps to the exit.
- Leave the roller angle at 0 to fit it to the size, or set 3° to 30° yourself and see what happens when it is too small.
- Meter the infeed conveyors from your program, so that items do not jam at the exit.
- Choose one of the drives below. The program assigns the matching signals and address size. A basic inverter has a few settings, an advanced one also has speed limits, an S-curve, a current limit, a brake and automatic fault reset.
- Set the *Permitted load* and see what your program does when the drive overheats, or stop the motor with *Block drive*.
- With a geared motor, choose the *Motor power*. The panel shows the recommended power for the load, the highest load for the chosen motor and the whole calculation.
- Stop the drive from your PLC program when an E-STOP or a safety device trips.

**Rollers.** With the exit in the centre, the rollers form a herringbone and pull items to the centre line. With the exit on one side, all rollers lean the same way and items line up along that side. At angle 0 the rollers are skewed just enough to bring an item from the far edge to the exit within three quarters of the length. A bed that is too short for this at 30° grows on its own.

**Jams.** Items move only by friction. Two items that reach the exit side by side and do not fit wedge between the narrowing sides, as on a real merge. Feed items one after the other, at least one item length apart.

**Sensors** mounted on the merge take the width of the bed at their place.

**Simulate fault:** The drive stops and reports a fault in its own way, for example by a bit, a state or a fault code.
### Belt merge

A wide belt conveyor with rails set at an angle. The belt carries items forward and the rails guide them to a narrower exit.

**What you can do:**
- Set the infeed width and the exit width, and place the exit in the centre, on the left or on the right.
- Choose how many conveyors feed it. They snap side by side, and the next conveyor snaps to the exit.
- Leave the rail angle at 0 to fit it to the size, or set up to 45° yourself.
- Meter the infeed conveyors from your program, so that items do not jam between the rails.
- Choose one of the drives below. The program assigns the matching signals and address size. A basic inverter has a few settings, an advanced one also has speed limits, an S-curve, a current limit, a brake and automatic fault reset.
- Set the *Permitted load* and see what your program does when the drive overheats, or stop the motor with *Block drive*.
- With a geared motor, choose the *Motor power*. The panel shows the recommended power for the load, the highest load for the chosen motor and the whole calculation.
- Stop the drive from your PLC program when an E-STOP or a safety device trips.

**Rails.** At angle 0 the rails stand at 15°, or steeper when the conveyor is short. Before the exit they run straight for 15 cm. The part of the belt before the rails has ordinary side guides, which open where another conveyor joins from the side. A conveyor that is too short for rails at 45° grows on its own.

**Jams.** Items slide along the rails and often turn on the way. Two items that reach the narrow part together can wedge between the rails, as on a real merge.

**Simulate fault:** The drive stops and reports a fault in its own way, for example by a bit, a state or a fault code.
### Chute / gravity conveyor

An inclined slide without a drive, typically the end of a sorting lane.

**What you can do:**
- Set the drop and sliding speed.
- Add an end stop, so that goods collect.
- Put a photo eye on it and delay it in the program, so that you do not sort into a full lane.

## Sorting

### Angled spur / merge

A short conveyor with an angled edge that joins a side lane to the main line, usually behind a wheel sorter.

**What you can do:**
- Point at the side of a straight conveyor: it snaps there at 30°, 45° or 60°, as an infeed or an outfeed, and the side guide opens.
- It stays joined when you change its angle or length.
- Alignment rollers turn goods with the long side along the lane.
- Choose one of the drives below. The program assigns the matching signals and address size. A basic inverter has a few settings, an advanced one also has speed limits, an S-curve, a current limit, a brake and automatic fault reset.
- Set the *Permitted load* and see what your program does when the drive overheats, or stop the motor with *Block drive*.
- With a geared motor, choose the *Motor power*. The panel shows the recommended power for the load, the highest load for the chosen motor and the whole calculation.

**Simulate fault:** The drive stops and reports a fault in its own way, for example by a bit, a state or a fault code.
### SWD – swivel wheel sorter

Rows of driven wheels that turn and send goods left, right or straight on without stopping.

**What you can do:**
- Choose the angle and the directions; unused direction signals disappear.
- Set the switching time and interlock the turn: wheels must not turn under a carton.
- Choose one of the drives below. The program assigns the matching signals and address size. A basic inverter has a few settings, an advanced one also has speed limits, an S-curve, a current limit, a brake and automatic fault reset.
- Set the *Permitted load* and see what your program does when the drive overheats, or stop the motor with *Block drive*.
- With a geared motor, choose the *Motor power*. The panel shows the recommended power for the load, the highest load for the chosen motor and the whole calculation.

**Simulate fault:** The drive stops and reports a fault in its own way, for example by a bit, a state or a fault code.
### SWD in a conveyor

A wheel sorter built into a long roller conveyor. The rollers make room for it, and the belt of the conveyor drives its wheels, so it always runs at the speed of the conveyor and stops with it.

**What you can do:**
- Point at the place on a roller conveyor driven by one belt. One conveyor can hold several of them.
- Read the distance from the start of the conveyor while you drag, or type it in the panel.
- Dock an angled spur to its side: it snaps into place and the side guide opens.
- Three rows of wheels (0.4 m) are enough for common cartons and totes. A longer sorter turns only the rows at the docked spur.
- The PLC only turns the wheels. Interlock the turn: wheels must not turn under a carton.

**Simulate fault:** The wheels stay at their last angle. They still turn with the conveyor.
### 90° transfer

A roller section with belts that rise between the rollers and carry goods out at a right angle.

**What you can do:**
- Hold goods on it by stopping its drive.
- Write the sequence: stop the item, raise the belts, move it out, lower the belts.
- Set the lifting time and the speed of the cross belts. It is separate from the speed of the rollers.
- Choose one of the drives below. The program assigns the matching signals and address size. A basic inverter has a few settings, an advanced one also has speed limits, an S-curve, a current limit, a brake and automatic fault reset.
- Set the *Permitted load* and see what your program does when the drive overheats, or stop the motor with *Block drive*.
- With a geared motor, choose the *Motor power*. The panel shows the recommended power for the load, the highest load for the chosen motor and the whole calculation.

**Simulate fault:** The rollers and belts stop. Lifting still works. The drive stops and reports a fault in its own way, for example by a bit, a state or a fault code.
### 90° transfer in a conveyor

A 90° transfer built into a long roller conveyor driven by one belt. The rollers and the lifting cross belts take their drive from that belt. A sensor placed on the transfer holds every item in position until the PLC lets it go straight on, left or right.

**What you can do:**
- Choose the stop blade when you add the transfer or later: none, lowered together with the release signal, or driven by its own PLC signal.
- Point at the place on the conveyor with zone sensors or on a roller conveyor driven by one belt. One conveyor can hold several transfers.
- Write the sequence: wait for the sensor, raise the belts, check that the exit is free, run the belts, wait until the item has left, lower the belts. The belts always run when the PLC gives the signal: the simulator does not look at occupancy.
- Set the speed of the cross belts: 0 gives the speed of the conveyor, another value is their speed when the conveyor runs at 100%.
- Add extra conditions separately for the straight, left and right exit. For the sides they only change the inputs OK_L and OK_R.
- Let goods go straight on with one signal. To let them pass by themselves, switch this signal off in the signal list.
- Goods can leave sideways, but not enter from the side.

**Simulate fault:** The rollers and belts stop, and the lift stays where it is.
### Turntable

A roller platform that rotates by 90° and hands goods over in another direction.

**What you can do:**
- Set the rotation and roller speed.
- Connect conveyors on up to four sides.
- Set the *Permitted load* and see what your program does when the drive overheats, or stop the motor with *Block drive*.

**Simulate fault:** Rotation and rollers stop, and FLT turns on. Clear the fault and reset it with an edge of RST.
### Pusher

A paddle on a pneumatic cylinder beside the conveyor that pushes goods sideways into a chute or onto another lane.

**What you can do:**
- Set the paddle width, speed and side, and the cylinder type.
- Work out the right moment from a photo eye and a timer or an encoder.
- Check the end positions and detect a paddle that did not get there in time.

**Simulate fault:** The paddle stops where it is.
### Stopper

A bar that rises between the rollers and holds goods.

**What you can do:**
- Choose what happens without a signal: passing or blocking. The name of the output changes with it.
- Meter goods, create gaps and hold items for reading or weighing.

**Simulate fault:** The bar does not move.

## Vertical and storage

### Vertical lift

A platform with one or two roller conveyors that carries goods between levels.

**What you can do:**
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

**PLCopen commands.** You can use them from the PLC with or without a technology object.

**Clearance sensors.** The sensors stand at the floor on both sides of the lift and look straight up to the top of its frame, so they see an item sticking out at any height. With 2 or 3 sensors they stand next to each other across the conveyor, at the distance you set: number 1 is on the left in the direction of flow. Each sensor has its own signal, which is 1 when the way is clear, so a loss of power also reads as "do not move". The program does not stop the lift by itself: if you drive with an item sticking out, it tilts, jams or falls.

- **Offset above 0** looks outside the platform. It does not see goods standing correctly on the lift. Goods waiting on the next conveyor must stop further away than the offset.
- **Offset below 0** looks through the nearest gap between the last rollers, to check that this section is empty.

With two conveyors side by side each one has its own set, and sensors with the same number share one signal.

The other beam direction, *across, above the rollers*, moves with the platform. The first beam looks 1 to 5 cm above the rollers and the next ones are stacked above it at the distance you set.

**Two conveyors in line** share one frame, so goods roll from one to the other without a gap. The platform is then twice as long, and the clearance sensors are at its outer ends.

**Which conveyor is number 1:** the first in the direction of flow, the left one, or the lower one. With two levels the entered levels are the heights of the lower conveyor.

**Simulate fault:** The axis and the platform rollers stop and a fault is reported. Clear it and then reset it.
### Stacker crane with rack (ASRS)

A rack on both sides of an aisle with a crane that stores and retrieves goods. Column 1 is the station where conveyors hand goods over.

**What you can do:**
- Choose how the PLC sets the position: in millimetres, by the bay number on the rack or by a number from your own position table.
- Choose the load carrier: carton, tote, EUR pallet or a custom size. The rack, fork, speeds and capacity are set to match.
- Set the number of columns and levels, bay sizes and the speed of all three axes.
- Calculate bay coordinates in the program and keep a map of the warehouse.
- Write the storage and retrieval sequence. With the fork extended, travel is locked.
- Set the fork capacity and test an overload, or block the drive.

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

**Simulate fault:** All axes stop, and FLT turns on. Clear the fault and reset it with an edge of RST.

## Pallets and robots

### Pallet roller conveyor

A conveyor with heavy rollers for pallets. Pallets travel along their bottom boards.

**What you can do:**
- Set the length, width, speed and height.
- Choose one of the drives below. The program assigns the matching signals and address size. A basic inverter has a few settings, an advanced one also has speed limits, an S-curve, a current limit, a brake and automatic fault reset.
- With a geared motor, choose the *Motor power*. The panel shows the recommended power for the load, the highest load for the chosen motor and the whole calculation.
- Set the *Permitted load* and see what your program does when the drive overheats, or stop the motor with *Block drive*.
- Stop the drive from your PLC program when an E-STOP or a safety device trips.

**Simulate fault:** The drive stops and reports a fault in its own way, for example by a bit, a state or a fault code.
### Pallet chain conveyor

A conveyor with three chains for pallets. Pallets travel across their bottom boards.

**What you can do:**
- Connect it to the side of a pallet transfer.
- Choose one of the drives below. The program assigns the matching signals and address size. A basic inverter has a few settings, an advanced one also has speed limits, an S-curve, a current limit, a brake and automatic fault reset.
- With a geared motor, choose the *Motor power*. The panel shows the recommended power for the load, the highest load for the chosen motor and the whole calculation.
- Set the *Permitted load* and see what your program does when the drive overheats, or stop the motor with *Block drive*.
- Stop the drive from your PLC program when an E-STOP or a safety device trips.

**Simulate fault:** The drive stops and reports a fault in its own way, for example by a bit, a state or a fault code.
### Pallet conveyor for a stacker crane

A conveyor on which a stacker crane picks up and puts down pallets. The space between its three chains is left for the fork.

**What you can do:**
- Place it at the crane station on either side of the aisle and connect the other end to another pallet conveyor.
- Choose the pallet type and the end where the crane stands. The drive moves to the other side.
- Add your own sensors as on other conveyors. A pallet ready for pickup stands with its front flush with the end at the crane.
- Choose one of the drives below. The program assigns the matching signals and address size. A basic inverter has a few settings, an advanced one also has speed limits, an S-curve, a current limit, a brake and automatic fault reset.
- With a geared motor, choose the *Motor power*. The panel shows the recommended power for the load, the highest load for the chosen motor and the whole calculation.
- Set the *Permitted load* and see what your program does when the drive overheats, or stop the motor with *Block drive*.
- Stop the drive from your PLC program when an E-STOP or a safety device trips.

**Simulate fault:** The drive stops and reports a fault in its own way, for example by a bit, a state or a fault code.
### Pallet transfer 90°

A roller section with chains that rise between the rollers and carry a pallet out at a right angle.

**What you can do:**
- Stop a pallet on it, raise the chains, move the pallet out and lower the chains.
- Set the lifting time and the chain speed.
- Choose one of the drives below. The program assigns the matching signals and address size. A basic inverter has a few settings, an advanced one also has speed limits, an S-curve, a current limit, a brake and automatic fault reset.
- Set the *Permitted load* and see what your program does when the drive overheats, or stop the motor with *Block drive*.
- With a geared motor, choose the *Motor power*. The panel shows the recommended power for the load, the highest load for the chosen motor and the whole calculation.

**Simulate fault:** The rollers and chains stop. Lifting still works. The drive stops and reports a fault in its own way, for example by a bit, a state or a fault code.
### Pallet turntable

A platform with heavy rollers that turns a pallet by 90° and hands it over in another direction.

**What you can do:**
- Set the rotation and roller speed.
- Connect conveyors on up to four sides.
- Set the *Permitted load* and see what your program does when the drive overheats, or stop the motor with *Block drive*.

**Simulate fault:** Rotation and rollers stop, and FLT turns on. Clear the fault and reset it with an edge of RST.
### Pallet lift

A lift for loaded pallets: four posts, a geared motor on top and a carriage raised by chains.

**What you can do:**
- Choose the conveyor on the carriage: rollers for pallets lengthwise or chains for pallets crosswise. It fits the pallet conveyors and snaps to them at every level.
- Enter the largest height of the load with the pallet. The frame ends at least 0.35 m above it.
- Control it in the same way as the vertical lift: servo, direction bits, positioner, or a simple lift with level sensors.
- Place your own sensors on the carriage. They travel with it, so they see the pallet at every level.
- Use the clearance sensors on both sides to stop the lift when the load sticks out.
- Set the *Permitted load* and see what your program does when the drive overheats, or stop the motor with *Block drive*.

**Simulate fault:** The axis and the conveyor on the carriage stop and a fault is reported. Clear it and then reset it.
### Pallet stand

A stand on which a pallet rests on two rails. It leaves room underneath for a vehicle.

**What you can do:**
- Match the length, width and height to the pallet.
### Pallet magazine

A magazine of empty pallets above a conveyor. It hands them out one by one or collects them on a stack.

**What you can do:**
- Choose the pallet type, capacity and cycle time.
- Program refilling in the PLC: LOW, EMPTY and FULL report the stock.
- Refill pallets with the button in the panel.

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

**Simulate fault:** The command ends, ERR turns on, and ERR_ID is 32. Clear the fault and reset it with an edge of RST.
### Layer palletizer

A palletizer that stacks goods in full layers. Cartons enter at the top, and a lift brings the pallet under the finished layer.

**What you can do:**
- Set the infeed height, the infeed belt and the layer pattern.
- Program the cycle: pallet to the centre, LAY_RDY, PUT_LAY for every layer, LOWER and move out.
- Send your own number of items per layer in LAY_QTY.
- Set the *Permitted load* and see what your program does when the drive overheats, or stop the motor with *Block drive*.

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

**Simulate fault:** The command ends, ERR turns on, and ERR_ID is 32. Clear the fault and reset it with an edge of RST.
### Pallet wrapper

A pallet wrapper: turntable, rotary arm, ring or hood machine. A wrapped pallet is one solid load.

**What you can do:**
- Set the rotation speed, number of turns and film overlap. The cycle time and film use follow from them.
- Stop it halfway and finish from the same position with the same command. A roller command ends the interrupted cycle: the film is cut, and the pallet leaves once the machine is back home.
- Practise running out of film, and fit a new roll with the button in the panel.
- Set the *Permitted load* and see what your program does when the drive overheats, or stop the motor with *Block drive*.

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

**Simulate fault:** The command ends, ERR turns on, and ERR_ID is 32. Clear the fault and reset it with an edge of RST.
### Pallet check: weight and contour

A station that weighs a pallet and checks its height and whether the load sticks out.

**What you can do:**
- Set the limits for weight, height and overhang.
- Stop the pallet in the centre, wait for MEAS_DONE and route it by PAL_OK or PAL_NOK.
- Receive the weight and height as digits or as DINT and INT numbers.

**Simulate fault:** The rollers stop and FLT turns on. The measurement does not finish.

## Sensors

### Photo eye

Detects goods passing by. You place it anywhere on a conveyor, and it takes its width, height and name from it.

**What you can do:**
- Choose retro-reflective, through-beam or diffuse operation.
- Choose whether 1 means goods or a clear path. By default a retro-reflective one gives 1 when the path is clear, and the others give 1 when they see goods.
- Set the beam height. At the default 80 mm it sees the load but not an empty tray; to detect the tray, go below 50 mm.
- Add switch-on and switch-off delays.

**Simulate fault:** Dirty optics: the beam counts as interrupted.
### Sensor between rollers

A sensor between two rollers next to the side frame. It looks up from below, so it detects the bottom of the goods, including an empty tray.

**What you can do:**
- Place it on a straight, curved, accumulating, gravity or angled roller conveyor or on a turntable. It snaps to the nearest gap between rollers.
- Drag it across the conveyor to place several sensors side by side in one gap. At the frame it sees the whole gap, away from it only what is above it.
- Turn it by 180° to move it to the other side frame. On conveyors with O-rings it always stands on the side without them.
- Choose whether 1 means goods or a clear path.
- Add switch-on and switch-off delays.
- It does not fit on belt conveyors, flexible conveyors or conveyors with angled rollers.

**Simulate fault:** Dirty window: the sensor reports goods all the time.
### Inductive sensor

Sees only steel, a few millimetres in front of its face. Mounted from below, it detects a steel tote or a steel pallet; mounted at the side, the retracted plate of a pusher.

**What you can do:**
- Place it from below between the rollers or at the side of the frame. On a conveyor without gaps between rollers it goes to the side by itself.
- Drag it across the conveyor to place several sensors side by side in one gap. Each sees only what is above it.
- Choose the housing: M12, M18, M30 or a 40 × 40 mm cube. A larger one has a longer range.
- Choose whether 1 means an object or a clear path.
- Set the material of a tote or a pallet to steel in the goods source. Cardboard, plastic and wood stay invisible.
- It also sees a raised stopper or stop blade when it stands right under or next to it.

**Simulate fault:** The sensor sees nothing.
### Capacitive sensor

Sees any material close to its face: cardboard, plastic, wood and metal. Mounted from below, it detects the bottom of the goods.

**What you can do:**
- Place it from below between the rollers or at the side of the frame. On a conveyor without gaps between rollers it goes to the side by itself.
- Drag it across the conveyor to place several sensors side by side in one gap. Each sees only what is above it.
- Choose the M18 or M30 housing. The larger one has a longer range.
- Choose whether 1 means an object or a clear path.
- Add switch-on and switch-off delays.

**Simulate fault:** The sensor sees nothing.
### Roller lever limit switch

A mechanical switch. Goods or a moving machine part press the roller and tilt the lever.

**What you can do:**
- Place it from below between the rollers, where the bottom of the goods presses it, or at the side of the frame.
- Drag it across the conveyor to place several sensors side by side in one gap. Each sees only what is above it.
- Set how far the side lever reaches over the track. It must reach the side of the goods.
- Choose whether 1 means pressed or released.

**Simulate fault:** The contact does not switch.
### Barcode scanner

Reads barcodes and text from labels and hands the result over character by character. Five heads are available, each with its own appearance and typical reading side.

**What you can do:**
- Read the unit number, supplier code or article code from barcodes, label text with a camera, codes of the parts in a tote, or the tray code.
- Trigger the reading with its own photo eye or from the PLC.
- Put a scanner reading from the side on its own post or bolt it to the conveyor.
- Read a fixed number of characters. A code of a different length gives NoRead or is cut off.
- Add a share of random NoReads, or damage labels in the goods source.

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

**Simulate fault:** Every reading fails; with the layout without acknowledgement RDY drops as well, and with the illuminated camera TRIG_RDY drops and no results arrive.
### Labeller

A labeller next to the conveyor. It labels goods from the top, from the left or from the right. It applies ready-made labels from a roll, or prints them with content sent by the PLC. The applied label stays on the goods, and scanners read it.

**What you can do:**
- Choose a small label with a barcode only or a logistics label with supplier data, as in the goods source.
- Choose labels from a roll with your own code pattern, or printed labels whose characters come from the PLC.
- Start it with its own photo eye, which places the label at the set distance from the front, or with the APPLY bit.
- Practise a missing label, a missed item, an empty roll and rejected data.
- Switch it to applying from the left or from the right.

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

**Simulate fault:** The pad returns, auto mode ends, and ERR_ID stays 32 until reset.
### Dynamic scale

A conveyor that weighs goods as they pass and compares the result with two limits.

**What you can do:**
- Set the limits, measuring time and uncertainty.
- Tare from the PLC or with the TARE button on the panel, for example with an empty tray. The RESET button clears a drive fault.
- Read the last result, the tare and the last five measurements on the panel.
- Continue the side guides of the conveyor at the infeed or outfeed. The scale has none of its own.
- Receive the weight as digits or as a DINT number.
- Choose one of the drives below. The program assigns the matching signals and address size. A basic inverter has a few settings, an advanced one also has speed limits, an S-curve, a current limit, a brake and automatic fault reset.
- Make sure items pass one at a time; with two side by side or in a row there is no measurement. A stack is weighed as a whole.

As digits, the weight is a sign and 7 digits in grams, highest first, with leading zeros. This layout is our own, because manufacturers use different ones. A tote weighs 2.2 kg empty and a tray 1.5 kg by default.

**Simulate fault:** The result is 5 kg too high, and the drive stops with a fault.
### Dimensioning gate

A frame around the conveyor with two pairs of light grids. It measures the length, width, height and angle of passing goods and checks the dimensions against limits. The cabinet with the controller and a display with the last result are on the frame.

**What you can do:**
- Set the largest permitted dimensions, the clearance and the side of the cabinet.
- Place it at the joint of two conveyors: it snaps there, and a 10 mm gap opens between the belts for the beam from below. Between rollers the beam passes without it.
- Measure goods lying askew: length and width are the real sides of the item, and the angle is a separate result.
- Receive results as digits or as INT numbers. The result is ready when the item has left the gate.
- Match the result to the right item further down the line.

As digits, each dimension has 4 digits in millimetres, highest first, with leading zeros. The length is always the longer side. The angle runs from the direction of travel to that side, from −90.0° to 90.0° in steps of 0.1°: a sign and 3 digits, or an INT number.

**Simulate fault:** PE stays on and every item is reported as too large.
### Encoder

A measuring wheel that measures belt travel. It works like an encoder wired to a counter module: the PLC gets the finished count, not single pulses, so nothing is lost at any belt speed. It hangs under the conveyor, pressed against the returning belt or against a roller, and takes its name from that conveyor. When you place it, it finds a free spot between the legs and the motor.

**What you can do:**
- Set the number of counts per metre. At 1000, one count is 1 mm.
- Track goods by distance instead of time, so tracking survives a stop of the line.

The count starts at 0 when the simulation is reset. In the program, use only the difference between two counts. The count is a DINT and wraps around from its highest to its lowest value, like a counter module without limits; a DINT difference stays right.

**Simulate fault:** No effect in this version.

## Safety

### Safety pull rope

An emergency stop rope along a conveyor. You can stop the line from any point along it. A pull, a broken rope or the E-STOP button on the switch trips it, and it stays tripped until someone presses the blue button.

**Example.** Run a rope along a long conveyor line and connect its contacts to the PLC. A worker pulls it from any point and your program stops the line. Once the cause is gone, they press the blue button on the switch and then the acknowledge button.

**What you can do:**
- Pull the rope with a click in the hall or with the button in its panel.
- Reset it with the blue button on the switch. This works only when the rope is tight and the E-STOP button is released.
- Stretch it by its ends along several conveyors in one line. The supports adjust by themselves, at most 3 m apart.
- Turn it to the other side of the conveyor.
- Choose the contacts that report a trip. Read it in the PLC and stop the drives in your program.

**Simulate fault:** The rope breaks: both channels drop to 0 and the switch cannot be reset until you fit a new rope.
### Fence

Encloses a dangerous area. Sections snap together.

**Example.** Enclose a machine with a fence and add a safety door and an opening for the conveyor. The fence itself reports nothing; the door does.

**What you can do:**
- Set the length and height.
- Turn a section by 90° with R and bring it to the end of another one to make a corner.
### Hinged guard

A transparent flap next to a machine, hinged at the top. Its switch reports that it is closed with two channels but locks nothing, so it can also be opened during operation.

**Example.** Cover a drive that is rarely opened and that stops at once. When the guard opens, your program stops the drive and waits for an acknowledge after it closes.

**What you can do:**
- Open and close it with a click or with the button in its panel.
- Choose a key-operated switch or a coded sensor.
- Read it in the PLC and stop the drives in your program.

**Simulate fault:** Both channels drop to 0, even when the flap is closed.
### Safety door

A door in the fence of a machine, held shut by a solenoid lock. The PLC releases the lock, and only then can a person open the door.

**Example.** A door to a machine that takes long to stop. A person requests access, the PLC stops the machine and only then releases the lock. After leaving, the person closes the door and presses acknowledge outside the fence.

**What you can do:**
- Open and close the door by clicking its handle or window, or with the button in its panel. While it is locked, the click only shows a message.
- Choose how the lock works: power to unlock or power to lock.
- Stop the machine first, then release the lock, and let the machine start only when the door is closed and locked again.
- Use the request-to-enter button and its light, or switch them off.
- Read the closed and locked signals in the PLC and stop the drives in your program.
- Put it between two fence sections. They snap together, also at a right angle.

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

**Simulate fault:** The closed and locked signals of both channels drop to 0, and FLT turns on. The bolt stays where it is, so a locked door cannot be opened.
### Fence with conveyor opening

A fence section with an opening for a conveyor and the goods on it.

**Example.** Place this section where a conveyor enters a fenced cell.

**What you can do:**
- Put it across a conveyor: the opening moves over the conveyor and takes its width and height.
- Set the opening height in the panel or by dragging the ball at its top edge.
- Join it with fence sections and safety doors, also at 90°.

## Panels and signals

### Main control cabinet

The main cabinet with a control panel on the door and components inside. Its push buttons, main switch and E-STOP send signals to the PLC.

**Example.** One panel starts and stops the whole line. Your program reads START, STOP and E-STOP from its door, runs the conveyors and switches the lights.

**What you can do:**
- Add push buttons, lights, switches, contactors, relays and power supplies. Each gets its own bits, up to 24 added components.
- Save the cabinet as a template and use it in other scenes.
- Operate the panel with the mouse, open the door and switch components inside.
- Block a contactor armature to simulate a welded or dead contactor.

**Simulate fault:** The panel loses its power and its signals drop to 0. You can also simulate the fault of a single component in the interior editor: it stops supplying voltage.
### Power supply panel

A cabinet that supplies devices with 400 V AC, 48 V DC or 24 V DC through contactors, power supplies and circuit breakers.

**What you can do:**
- Choose the output voltage and arrange the interior yourself.
- Choose in a device which component feeds it. Without that voltage the device really stops working.
- Switch the power supply and contactors on in sequence and check their feedback contacts.
- Open the door, trip a breaker or block an armature.

**Simulate fault:** You simulate the fault of a single component: it stops supplying voltage.
### Push-button box

A box with one element or a set of your own: push buttons, lights, selector switches and E-STOPs. You operate it with the mouse.

**Example.** Place an E-STOP at every workstation and stop the line in the PLC program when its contact opens. Place the acknowledge button where the whole line is in view.

**What you can do:**
- Choose the *Mounting*: on its own post, on a conveyor at a right angle, on its side, or flat along it with the buttons facing up, as at a packing station. A new or dragged box snaps to a nearby conveyor by itself and moves along with it. Turning the box goes through the mountings.
- Set each push button to momentary or latching, and raised or flush.
- Open *Edit front panel* to add up to 16 elements, name and move them and set the size of the enclosure.
- Save the box as a template and use it in other scenes.
- Or choose one of five ready elements. STOP and E-STOP have NC contacts, so 1 means not pressed.
- Light up START, RESET and the LED in the head of the E-STOP from the PLC. The LED has its own output and does not depend on the contact.
- An E-STOP latches until you release it. Read it in the PLC and stop the drives in your program.

An edited box takes 4 B of inputs and 2 B of outputs, whatever is on it. With a third contact on an element it takes 6 B of inputs.

**Simulate fault:** STOP and E-STOP: the signal drops to 0, like a broken wire. START, RESET and the switch are not affected. In a box with an edited front panel all inputs drop to 0 and the lights go out.
### Signal tower

A signal tower with up to five lights and a buzzer.

**What you can do:**
- Choose the lights. Each one keeps its address, even when others are switched off.
- Show the state of the line: running, warning, fault.

**Simulate fault:** No effect in this version.
### LCD display

An LCD screen with a value from the PLC: a number, bit, time, date or text in IEC 61131-3 notation.

**What you can do:**
- Choose the data type, notation, caption and unit.
- Show items per shift, weight, cycle time, a step number or a message.
- Choose what text that is too long does: scroll, shrink or get cut off.

STRING text arrives as separate CHAR tags, one per character, and DT as two tags: DATE and TOD. 64-bit types (LREAL, LINT, LWORD) cannot be passed. Convert them to REAL or DINT in the PLC. You can add the same display to a control box or a cabinet door in the panel editor.

**Simulate fault:** No effect in this version.

## Goods

### Goods source

Supplies cartons, totes with parts, empty trays or pallets.

**What you can do:**
- Supply goods at intervals or on an edge from the PLC.
- Set size, weight, random variation, skew and an item limit.
- Put cartons and totes on system trays.
- Fill totes with up to three kinds of parts with barcodes, or mix in empty totes.
- Set the patterns of barcodes, supplier codes and article numbers.
- Supply goods without a label (default) or with one.
- Add randomly damaged labels: smudged, creased, torn or missing.
- Show it as a machine or as a transparent green block.

**Trays and totes.** Trays are optional: *Base* is *None* by default, and goods ride directly on the conveyor. A system tray measures 600 × 400 × 50 mm. A carton up to 568 × 368 mm sits in it, and a larger load rests on its edge. An empty tote always weighs 2.2 kg; the scale shows tote, parts and tray together. *Weight from* and *Weight to* apply only to cartons and pallets. Click a tote in the hall to add or remove parts, or change their codes.

| What to read | With what |
|---|---|
| code of a carton or tote | scanner, data *barcode* |
| tray code | scanner from the side, data *tray code* |
| barcodes of the parts | scanner from the top, data *codes of the parts in the tote* |

**Simulate fault:** No goods are supplied.
### Goods exit

Removes goods at the end of the line and counts them.

**What you can do:**
- Set the length, width and height of the zone, also by dragging in the hall.
- Use the counter or the pulse to check that everything arrived.
- Show it as a machine or as a transparent red block. It also works up to 0.5 m below the transport height.

**Simulate fault:** No effect in this version.

## Surroundings

### Platform

A raised floor. Goods and devices can stand on it.

**What you can do:**
- Set the length, width and height. Drag the balls at the edges to stretch it in both directions.
- Choose a solid surface or steel grating that you can see through.
- Add stairs at any edge.
### Stairs

Steel stairs to a platform.

**What you can do:**
- Bring them to the edge of a platform: they turn towards it and take its height. They stay with the platform when you move or resize it.
- Set the width, slope and handrails. Without a platform, set the height too.
- Hold Alt or turn snapping off to place them freely.
### Railing

A railing that looks like the handrails of the stairs.

**What you can do:**
- Bring it to the edge of a platform: it stands along the edge and fits between the corners, stairs and other railings.
- Drag the ball at its end or set the length. It stops exactly at a corner, stairs or the next railing.
- Join railings at 90° on the floor: turn one with R and bring it to the end of another.
- Add stairs where a railing stands: a passage opens by itself.
