# Welcome to the Nissan-LEAF-CCS wiki!

## Getting started
So you want to add CCS to your LEAF? You've come to the right place, this will be a detailed how-to for any DIYer. Please note that this project involves working on high voltage electronics, so get familiar with your local legislation so you know what safety training/certificates is needed before proceeding. It is also a smart idea to check if the vehicle will pass your country's vehicle inspection after getting this mod. 

## Parts needed
The BMW parts can be purchased from salvage yards to keep cost down. Other parts might be easiest to source new. If you spend some time finding deals, the entire project **should** be possible to complete under 700€. More detailed partlist found here: https://openinverter.org/wiki/BMW_I3_Fast_Charging_LIM_Module#LIM_peripherals

* BMW i3 LIM module (any year will do)
* BMW i3 CCS Charge port (with lock actuator)
* BMW Fast charge contactor (TE EVC135 RELAY, SPST-NO, DM (# 2138011-1) )
* Muxsan 3-port CAN-bridge (open source design, can be purchased from Muxsan, Dala, etc.)
* Isolated DC charge inlet voltage sense board (muehlpower https://openinverter.org/forum/viewtopic.php?p=28143#p28143 )
* RGB charge indication light (optional https://nl.aliexpress.com/item/4000437597282.html)

## Open issues
* We need a CAN log from Chademo V2X session. A standard charge session might work, but the V2X should be more reliable since it won't quit the charge if current demand is 0. Ideas?
* We need to fake a Chademo charge to get the contactors inside the battery to close, and also the contactors inside the power distribution module to close. After we have 400V all the way to the front of the car, we can try and get the CCS going.
* How to prevent Chademo connector from getting 400V while charging via CCS? Extra contactors most likely, NC variant?
* How to switch between CCS/Chademo mode? Automatically via CAN? Or a physical switch labelled Chademo/CCS that the user flips before charging? The latter will make it easier to wire everything up AND save power since we then don't need to power the BMW LIM module unnecessarily.
* The CAN-bridge needs to be connected to the LIM (Can #1), and also to the QC-CAN on the LEAF (CAN #2). We **might** also need to poll EV-CAN (CAN #3) in order to get more stats from the LEAF battery, since QC-CAN doesn't really supply much details. Luckily the 3-port CAN-bridge is perfect for this.

## Installation videos
Below are some example integration videos COMING SOON