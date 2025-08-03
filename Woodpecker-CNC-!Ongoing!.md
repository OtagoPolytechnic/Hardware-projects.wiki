# Ongoing woodpecker CNC machine instructions.

***

### 01/08/25 (Notes from sprint 1)

I am using [Chilipeppr](http://chilipeppr.com/jpadie), an online hardware fiddle that can take gcode, BRD, and SVG files and send GRBL commands to the woodpecker. 

The woodpecker runs on GRBL (1.1), "_An open source, embedded, high performance g-code-parser and CNC milling controller written in optimized C that will run on a straight Arduino_". [link to grbl github](https://github.com/grbl/grbl)

The woodpecker is powered by (**ADD PHOTO, VOLT AND AMP**) and connected to our slicer PC via USB.

To use Chilipeppr, I had to download a [Serial Port JSON Server](https://github.com/chilipeppr/serial-port-json-server/releases/tag/v1.96) and must run the exe so that chilipeppr can connect to have access to the slicer pc's USB serial communication to talk to the woodpecker. (**ADD PHOTO**)

When connected (**ADD How to connect**), I had to calibrate the axis readings. The most important one to calibrate is the Z axis as that is the height of the drill bit. To do this you need to move in incliments up or down do get to the level you would like to cut using the Axis tab as shown here: ![IMG20250801142010](https://github.com/user-attachments/assets/32c6e7d7-e0fd-4f05-888c-4fc3944c82b8)

Then when at the level you want hit the little arrow on the Z axis and click zero out Z axis. **These calibrations will not be saved to the machine nor the website when reset or unplugged to remember to check everytime**

![IMG_20250804_084928-mh](https://github.com/user-attachments/assets/5d62d787-a03d-4941-878f-e58a4d4ef843)




