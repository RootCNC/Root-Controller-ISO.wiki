# Root Controller ISO Electrical characteristics
This section is split up into the isolation zones of the controller

## Primary PSU
### PSU
This is denoted a "V" and "0V_V" for supply and return respectively on the case sticker 

| **Parameter** | **Min** | **Typ** | **Max** |**Unit**|
|--|--|--|--|--|
| Vin (V wrt 0V_V) | 9 |24|36|V|
|Current (Fuse Protected) (*1)|  |0.86|(*2)|A|
|Input Isolation voltage  [V vs 0V]| 1.5 |||KV
-   (*1) – This is current draw of the Root CNC controller including worst case power export via output pins. This does not induce the exported power on V pins (Such as powering inductive probes)
- (*2) - Installed fuse is TBD
-  (*3) – 0V is the isolated floating voltage on the Root CNC controller – Do Not connect this to chassis

### Input
The inputs to the Root controller are referenced to the 0V_V of the Primary PSU. All input are isolated to the rest of the system.

The Input are arranged to accept either an Open-Collector/ Open-Drain switch or a standard mechanical switch. Depending on the Primary PSU voltage this switching current will vary. 
| **Parameter** | **Condition** |**Min** | **Typ** | **Max** |**Unit**|
|--|--|--|--|--|--|
| Switching Current |(*1) |2.7||10|mA|
| |V = 12V ||2.7||mA|
|  |V = 24V ||5.8||mA|
|  |V = 36V ||8.9||mA|

* (1) Over full operating conditions 
