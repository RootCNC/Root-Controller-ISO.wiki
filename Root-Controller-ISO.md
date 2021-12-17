Welcome to the ESP32-GRBL-Root-Controller wiki!

# About
At its core the Root controller is a ESP32 GRBL isolated motion controller (FluidNC). What makes this controller different is the focus of providing isolated inputs, outputs (Steppers are done via external opto isolated drivers), USB, Relays, MOSFETs and RS485, for all those heavy duty CNC machine.

## Key features 
1. 6 axis motion control (Axis ganging can be done via software)
2. Wide input voltage range (6-30V)
3. Wifi Support for remote control and job loading
4. SD card
5. 9 Isolated input (supporting NPN inductive switches and Standard NC/NO switches)
6. 3 isolated Relay outputs for switching high voltage outputs, say a compressor
7. 3 isolated MOSFET, perfect for driving solenoids for coolant or mist
8. Dedicated Laser output port. 
