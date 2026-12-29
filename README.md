# Intralogistic Simulator (PLC) — DEMO

A few words first: thanks for stopping by. I built this as a training tool, and maybe even something you could use for a kind of virtual commissioning. If you're fed up with other applications, their limitations and their lack of support for the specific devices you run into in logistics, you've come to the right place.

For now this is a DEMO, released to a wider group. I haven't fully decided whether I'd like IntraSim to be paid, even if it ends up being a token amount. I also don't want to fight anyone over copyright or privacy policies. I'd just like people to be able to grow in automation. Some things still need polishing.

A lot of what's in here comes from my experience in warehouse automation. Maybe you'll have some other ideas, and I'd be happy to hear them. I tried to make it as PLUG AND PLAY as I could, so that setting it up isn't overcomplicated. The only overcomplicated part is what the devices can do, or really, how you control them.

The number of devices should make an impression: there are **55** of them in the demo. Have a look through the [device documentation](docs/devices.md) to get to know them.

IntraSim PLC is an intralogistics simulator for PLC programmers. You build a line of conveyors, sensors, drives and cabinets in a 3D hall, write the controller program in LAD or ST, and watch goods move. You can also connect the scene to a real or simulated Siemens PLC and exchange the process image live.

**This is a demo version for evaluating the program, without warranty.** In the demo:

- A scene can have at most **20 devices**.
- A session lasts **45 minutes** from the first time you enter a scene. After that, the program saves your scene and closes. Start it again to keep working.
- Some devices are marked “coming soon” and some are still in development.

## Screenshots

**Start screen**

![Start screen](docs/img/screens/start.jpg)

**A sorting line running in the 3D hall**

![A sorting line running in the 3D hall](docs/img/screens/hall.jpg)

**Settings of a selected conveyor**

![Settings of a selected conveyor](docs/img/screens/conveyor.jpg)

**Signals and addresses, with tag export for TIA Portal and STEP 7**

![Signals and addresses, with tag export for TIA Portal and STEP 7](docs/img/screens/signals.jpg)

**Built-in controller program editor with live values**

![Built-in controller program editor with live values](docs/img/screens/program.jpg)

## Running

Download `IntraSim.zip` from Releases, extract it to a folder of your choice and run `IntraSim.exe` on Windows 10 or 11. It starts a small local server (localhost only) and opens the program in a window. Scenes and settings are saved next to the program.

## Connecting to a PLC

Connections are optional plugins in the `plugins` folder. The program works without any of them. The PLCSIM and PLCSIM Advanced plugins use libraries from your own Siemens installation; the simulator ships **no manufacturer files**. Direct S7 (Ethernet), Modbus TCP and OPC UA are the program’s own implementations. To use PLCSIM, PLCSIM Advanced or TIA Portal you need your own Siemens software and licences.

## Notice

The devices are modelled on typical products on the market and simplified. The names of controllers, programs and industrial networks belong to their owners. Independent software, not affiliated with Siemens AG. The program does not replace documentation or safety acceptance.

## Documentation

- [Device reference](docs/devices.md)

Version 0.59.1.

## Antivirus warnings

Some antivirus engines may flag `IntraSim.exe`, and Windows may warn you before the first start. We believe these are false alarms. The program is a fresh release that few people have downloaded, and it has no digital signature yet, so some engines treat it as suspicious. Labels such as "Generic", "Heur" or "ML" usually mean an automatic guess, not a match with a known virus.

You can check your copy yourself:

1. Download it only from the Releases page of this repository.
2. Run `Get-FileHash IntraSim.exe` in PowerShell. The SHA-256 of the current release is `c16044ec93fce03a959f7375bec82f8b56a873e3500e2b1985782aa1862b2e55`.
3. See the [VirusTotal report for exactly this file](https://www.virustotal.com/gui/file/c16044ec93fce03a959f7375bec82f8b56a873e3500e2b1985782aa1862b2e55).

Please do not turn off your antivirus. If the hash is different or you are not sure, do not run the file.
