# Adding RTC functionality to the Miyoo Mini Plus / Miyoo Mini

## Update 2023-10-31
Proper RTC mod has now also been achieved on the Miyoo Mini by adding a 3.3V LDO regulator to VBAT
The SoC was removed and the trace cut in the same way as on the MMP

![image](https://github.com/anzz1/miyoomini-resources/assets/6023076/ca130c64-067e-4a18-915b-e97afca739b5)
![image](https://github.com/anzz1/miyoomini-resources/assets/6023076/ee83dc18-98bb-4baa-9331-9c1fda8c6867)


## Update 2023-08-19
Proper RTC mod has been achieved by removing the SoC, then cutting a trace beneath the SoC that connects AVDD_RTC to VDD and then doing the mod.   
No more LED lighting up or powering parts of the system. Current draw down to 33uA

The need to remove the SoC makes the mod even less accessible for an average user.

[Video of the mod process](https://www.youtube.com/watch?v=jeSDyQ2cRbY)



***

RTC (real time clock) can be very useful in games such as Pokémon.

The Miyoo Mini plus's SOC, Sigmastar SSD202D, has a low power RTC built in, ~~but it is not connected on the pcb (Pin 17).~~ which is connected to VDD underneath the SoC, so it only works when the device is on.

From the Datasheet:

Feature list:  
![image](https://github.com/anzz1/miyoomini-resources/assets/6023076/cac07993-e925-41cd-9735-4ce799ac744c)

Pinout:  
![image](https://github.com/anzz1/miyoomini-resources/assets/6023076/0177675a-5a61-4e58-a2b2-cff437bbedfc)

Specs:  
![image](https://github.com/anzz1/miyoomini-resources/assets/6023076/a9fd71ed-c68b-41ef-9551-74c868b4cd63)

On the PCB:  
![image](https://github.com/anzz1/miyoomini-resources/assets/6023076/e00fb57b-c2a5-40c3-9823-bd1ec1f6b681)

The PMIC on the MM+ (AXP223) has an always-on voltage output for RTC applications that can supply up to 30mA (Pin 46):

Specs:  
![image](https://github.com/anzz1/miyoomini-resources/assets/6023076/60f5abb5-3eb7-411c-ba50-22b54ee013b7)

Pin list:  
![image](https://github.com/anzz1/miyoomini-resources/assets/6023076/320a7743-700b-4255-a727-1ebac6ea77b5)

Pinout:  
![image](https://github.com/anzz1/miyoomini-resources/assets/6023076/d0a251c7-0a35-4fc8-b4c5-39f572363660)

[Kyek](https://github.com/duckyb) has found these points where this 3V rail might be taken from:

![image2](https://github.com/anzz1/miyoomini-resources/assets/6023076/422d4d62-990a-47dc-b3bc-dfc7989567df)

He also traced what else is connected to this rail:

![image1](https://github.com/anzz1/miyoomini-resources/assets/6023076/74fd4c14-e4b9-43c6-9ef2-fcca27685de5)


Connecting VCC_RTC(AXP223) and AVDD_RCC(SSD202D) does in fact work, as the clock keeps going even if the device is turned off.

This is how I connected them:

![IMG_1432 - Kopie](https://github.com/anzz1/miyoomini-resources/assets/6023076/0a8ecc97-c6c8-4377-9b64-5dedcb762669)

To make sure that OnionOS does not restore the time from currentTime.txt, I commented out line 538 of /.tmp_update/runtime.sh  
`# date +%s -s @$currentTime`

The pins on the SSD202D are tiny (.35mm pitch), experience in microsoldering and use of a microscope is advised.

It does have side effects, which need to be researched:

* The green power LED is always on after the mod (I removed the LED from the board)
* There is a constant power draw of 11.4mA (10.4mA without the LED) 

The RTC should only draw single-digit microamps, so it seems that the mod somehow forces other components on.

As it stands, the mod is not easily done by an end user (especially soldering to pin 17 on SSD202D),  
it might be possible to design a flex cable to easily interface with  pin 17 and make this accessible for everyone with a soldering iron.

_Thanks to everyone who was there holding my virtual hand while testing - tGecko_