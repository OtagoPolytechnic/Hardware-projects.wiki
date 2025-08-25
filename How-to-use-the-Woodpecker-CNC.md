# How to use the Woodpecker

Woodpecker controller: 3.2A

Firmware: GRBL 1.1

Power: 24V-5A

USB: Mini-USB

## Setup physical machine

<img src="https://github.com/user-attachments/assets/b474e5f7-9be4-4119-8cfe-27896c1ba256" width=70% height=70%>

***


The Woodpecker CNC is powered by 24V-5A barrel power adapter and is connected to the control PC via mini USB. 

<img src="https://github.com/user-attachments/assets/44f304dd-e3ad-4d8b-9de3-083c7c00ae2e" width=30% height=30%>
<img src="https://github.com/user-attachments/assets/503470b5-66af-46f5-bc54-88df62bc2bc3" width=30% height=30%>

***

The tool bit can be changed by unscrewing the nut holding the bit, similar to how you change a drill bit. 

<img src="https://github.com/user-attachments/assets/d2695d50-7498-40b0-b698-c19f9316ba77" width=30% height=30%> <img src="https://github.com/user-attachments/assets/4d6418c4-e5f5-4382-a132-3edd6835bc8b" width=30% height=30%>

***

We currently use a V groove bit that is protected by a rubber casing. These should be very sharp, so be careful when handling the tool bit. If you notice the bit is no longer sharp or point,y then it is time to replace it.

<img src="https://github.com/user-attachments/assets/265e0de3-5f49-44e8-b5d7-03d66e96e5c3" width=30% height=30%>


***

Our current setup to fasten PCB boards to the CNC plate is by using two bolts and washers. In the case for PCB cutting we need to support the opposite side of the washer. This isn't the ideal way to fasten to the CNC plate, so explore other setups if this doesn't work for you.

<img src="https://github.com/user-attachments/assets/cfb3d990-95a4-41a4-b365-d7f71909eea7" width=70% height=70%>


## Software

Now that you have setup the Woodpecker correctly, make sure you connect via USB to the control PC. 

There is a lot of different control software you can use to control and communicate with GRBL. For ease I used Chilipeppr. Chilipeppr is a web hardware fiddle. It provides an easy to use interface where you can upload and run gcode and control the Woodpecker.

Link: http://chilipeppr.com/jpadie
Note: Check you are on the GRBL 1.1 Chilipeppr workspace.

As this is a web interface we need to run a serial port server locally so the website can interface with the communication ports. Follow the instructions in the Serial Port JSON Server tab to download the Serial Port JSON Server (https://github.com/chilipeppr/serial-port-json-server/releases)

When you have downloaded the server, run it on the control PC and keep it running whist using the Chilipeppr interface.

When the Serial Port Server is running go back to the Chilipeppr website click connect to localhost.

<img alt="Screenshot from 2025-08-21 13-43-56" src="https://github.com/user-attachments/assets/18603979-6cd1-4f91-a895-cb7663c9405d" width=30% height=30%/>


If Chilipeppr connected correctly then the control PC's port list will show up. Find the correct port that is listed as GRBL and make sure the baud rate is set to 115200. Click the checkbox to connect.

<img width="504" height="183" alt="Screenshot from 2025-08-21 14-03-09" src="https://github.com/user-attachments/assets/e0cf08ab-fc3a-4ec5-8db4-3e11612f26a0" />

Now you have connected the Woodpecker to the Chilipeppr interface, the interface should update with loaded Woodpecker settings and axis coordinates. On the right side of the interface there is a 'Axes' tab, if not already click the down pointing arrow next to the 'L' button to expand the tab.

<img alt="Screenshot from 2025-08-21 14-08-21" src="https://github.com/user-attachments/assets/5d282367-f375-4ed8-bd0b-9faa5df43111" width=30% height=30%/>

Most likely the stated location of the Woodpecker is not correct in Chilipeppr. To calibrate both of them, you need to use the 'Jog' arrow buttons to move the Woodpecker axes to where you want to be point zero. (Some gcode starts from the bottom left of the plate, while others start in the middle of the plate so calibrate accordingly)

<img alt="Screenshot from 2025-08-21 14-08-51" src="https://github.com/user-attachments/assets/ac0101b3-59b0-4663-832a-cef8e747e00e" width=30% height=30%/>


When you are happy with the location of your X and Y axis, click the little arrow in the Axis label to bring up extra options. Click the 'Zero Out (X, Y, Z) Axis'. When you zero out notice the bit in the virtual 3D viewer moves to axis zero.

<img alt="Screenshot from 2025-08-21 14-12-47" src="https://github.com/user-attachments/assets/97a02676-a2ba-41ac-bc66-b9373c3e4dba" width=30% height=30%/>


Lastly calibrate Z (the height of the engraving bit). Zero needs to be touching the PCB or material cutting just enough to scrap/engrave but not too deep or else the bit could possibly snap. When you get close you can adjust the 'Move By' value to (1, 0.1, 0.01, 0.001 or custom) MM. This is helpful for more fine calibration. When you are happy with the Z level don't forget to zero out.

### Uploading Gcode

To upload a Gcode file use the 'GRBL Workspace' tab on the top left of the interface. Click the file icon button to bring up more options and click 'Open Gcode File' to upload from your PC. When opened you should see your file in the virtual 3D Viewer. 

<img alt="Screenshot from 2025-08-21 14-27-05" src="https://github.com/user-attachments/assets/b0afa7d6-8c85-4f8d-9009-8bf20e2de417" width=30% height=30%/>

### Running Gcode

First!: 
- Check you are happy with your XYZ axis calibration
- Check you have fastened the PCB or material to be engraved securely
- Ensure you and those with you are wearing safety glasses (drill bit can snap and fling)
- Double check that your PCB or material is big enough so that the the drill bit doesn't move off the material being engraved and make sure it won't hit the bolt fasteners. (You can do this by using the 'Jog' tool while looking at the 3D viewer. Go to each border: Top, Left, Right, Bottom and make sure the Woodpecker is still within its engraving area)

Buttons you need to know before running:
- Stop movement (Stops XYZ movements mid run)
- Stop spindle (Stops spindle spinning, stop movement button won't stop the spindle)
- Soft reset (Chilipeppr and woodpecker soft reset)

See photo below for their location

![annotely_image](https://github.com/user-attachments/assets/815650c6-4dd5-4d7e-931b-8d444b225157)

When you are ready to start your Gcode program click the play button in the 'Gcode' tab. There may be a pop up asking if you want to change engraving bit's. Dismiss this message and click the pause button to resume.

<img alt="Screenshot from 2025-08-21 14-53-01" src="https://github.com/user-attachments/assets/2c1ac9e3-2740-408f-b753-fe018d462979" width=30% height=30% />

Now your gcode program should be running correctly. If for some reason you need to stop your engraving mid way through use the stop movement, stop spindle buttons shown above. If it is cutting too deep or not deep enough you will need to stop the program and preform a soft reset using the soft reset button shown above. After a soft reset you will need to recalibrate the XYZ axis again.

That is all the basics you need to know. The best way to learn how to use the Woodpecker and Chilipeppr is to just play around.