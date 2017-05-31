1. Solder 330Ohm Resistors R1,R2
2. Solder 0.1uF Capacitors C1,C2
3. Solder 3mm LEDs LED1,LED2
4. Solder the 4 Fuseholders

**If using the LM34 skip step 5 and see **

5. Solder the 1kOhm Trimmer R3
Solder the the 5kOhm trimmer R4
6. Join in pairs the Anderson Powerpole housings and insert PCB contacts into housing.
7. Solder PCB Contacts and housing to board ensuring the correct orientation.
8. Install Amphenol Receptacle until locked in place, then solder.

**If not using the LM34 skip to step 14**

9. Solder long wires to the contacts of the LM34. Preferably use different colours and note which colour corresponds to which pin.
10. Open PSU case and locate heatsink. 
11. Put LM34 in thermal contact (use thermal grease or thermal pad) and secure by some means (Hot glue?).
12. Close PSU case and feed wires through gap in case, avoiding the fan.
13. Either Solder wires directly to IC1 or make use of jumper pins.

14. Insert 25A fuse into at least one of the fuse holders.
15. Plug PCB into PSU and power on at socket.
16. Use Voltmeter across output and adjust R3 until voltage reading is approximately 13.8V - Each PSU is different, the over-voltage cutoff is around this voltage so you may be able to go slightly higher, or might need to go slightly lower. While adjusting, if voltage drops to zero, then the overvoltage protection has been activated. Adjust R3 for lower voltage, power off the PSU and wait until PSU fan stops, Plug in and resume adjustments.

**If not using LM34**

17. Adjust R4 for a suitable default fan voltage. As load increases the fan will also increase.

**Current Sharing (for when using 2 PSUs)**
Join PCB's together via the Current Share (CS).
Join Power Output of one board, to the other board. **Caution: Outputs should be set to the same voltage or very similar voltages otherwise we risk damaging the PSU's and anything connected to them.**

 
