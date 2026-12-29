# Intralogistic Simulator (PLC) — DEMO

IntraSim PLC is an intralogistics simulator for PLC programmers. You build a line of conveyors, sensors, drives and cabinets in a 3D hall, write the controller program in LAD or ST, and watch goods move. You can also connect the scene to a real or simulated Siemens PLC and exchange the process image live.

**This is a demo version for evaluating the program, without warranty.** In the demo:

- A scene can have at most **20 devices**.
- A session lasts **45 minutes** from the first time you enter a scene. After that, the program saves your scene and closes. Start it again to keep working.
- Some devices are marked “coming soon” and some are still in development.

## Running

Download `IntraSim.zip` from Releases, extract it to a folder of your choice and run `IntraSim.exe` on Windows 10 or 11. It starts a small local server (localhost only) and opens the program in a window. Scenes and settings are saved next to the program.

## Connecting to a PLC

Connections are optional plugins in the `plugins` folder. The program works without any of them. The PLCSIM and PLCSIM Advanced plugins use libraries from your own Siemens installation; the simulator ships **no manufacturer files**. Direct S7 (Ethernet), Modbus TCP and OPC UA are the program’s own implementations. To use PLCSIM, PLCSIM Advanced or TIA Portal you need your own Siemens software and licences.

## Notice

The devices are modelled on typical products on the market and simplified. The names of controllers, programs and industrial networks belong to their owners. Independent software, not affiliated with Siemens AG. The program does not replace documentation or safety acceptance.

## Documentation

- [Device reference](docs/devices.md)

Version 0.59.0.
