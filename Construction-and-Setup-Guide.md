![Clean PCB](https://c1.staticflickr.com/5/4205/34472956633_aa4b96f688_b_d.jpg)
1. Solder 330Ohm Resistors R1,R2
2. Solder 0.1uF Capacitors C1,C2
3. Solder 3mm LEDs LED1,LED2
![PCB with Capacitors, Resistors and LEDs](https://c1.staticflickr.com/5/4203/35152834511_a3e1b8ba1c_b_d.jpg)
4. Solder the 4 Fuseholders
![Fuse Holders Top](https://c1.staticflickr.com/5/4276/34472952853_b95b8bc078_b_d.jpg)
![Fuse Holders Bottom](https://c1.staticflickr.com/5/4273/34438999544_8c2f756610_b_d.jpg)

**If using the LM34 skip step 5 and see **

5. Solder the 1kOhm Trimmer R3
Solder the the 5kOhm trimmer R4
6. Join in pairs the Anderson Powerpole housings and insert PCB contacts into housing.
7. Solder PCB Contacts and housing to board ensuring the correct orientation.
![Trimmers and Powerpoles](https://c1.staticflickr.com/5/4221/35152840391_4f450f52c3_b_d.jpg)
![Powerpoles Bottom](https://c1.staticflickr.com/5/4259/35116543782_b652eede70_b_d.jpg)

8. Install Amphenol Receptacle until locked in place, then solder.
![Receptacle](https://c1.staticflickr.com/5/4216/35152837261_62c445ef7c_b_d.jpg)

**If not using the LM34 skip to step 14**

9. Solder long wires to the contacts of the LM34. Preferably use different colours and note which colour corresponds to which pin.
10. Open PSU case and locate heatsink. 
11. Put LM34 in thermal contact (use thermal grease or thermal pad) and secure by some means (Hot glue?).
12. Close PSU case and feed wires through gap in case, avoiding the fan.
13. Either Solder wires directly to IC1 or make use of jumper pins.

14. Insert a suitable fuse into at least one of the fuse holders.
15. Plug PCB into PSU and power on at socket.
16. Use Voltmeter across output and adjust R3 until voltage reading is approximately 13.8V - Each PSU is different, the over-voltage cutoff is around this voltage so you may be able to go slightly higher, or might need to go slightly lower. While adjusting, if voltage drops to zero, then the overvoltage protection has been activated. Adjust R3 for lower voltage, power off the PSU and wait until PSU fan stops, Plug in and resume adjustments.

**If not using LM34**

17. Adjust R4 for a suitable default fan voltage. As load increases the fan will also increase.

**Current Sharing (for when using 2 or more PSUs)**

Join PCB's together via the Current Share (CS).

Link in parallel the two boards.

**Caution: Outputs should be set to the same voltage or very similar voltages otherwise we risk damaging the PSU's and anything connected to them.**


![Completed Unit](https://c1.staticflickr.com/5/4281/34472961393_ae42a143c9_b_d.jpg)