# Trilobot Building Instructions
Adapted from [Trilobot instructions](https://learn.pimoroni.com/article/assembling-trilobot).

## 1. Raspberry Pi
The micro SD card should already have Pi OS installed, plug the SD card into the Pi, connect a mini HDMI cable to a monitor and set up username, password wifi network.
- Username: pi
- Password: Name1234
- WiFi network: MiniRobots
- WiFi password: firstghost78

Config Settings
- Open a terminal and enter ```sudo raspi-config``` to open the Raspberry Pi config settings.
- Under Interfacing Options enable SSH, VNC, Camera and I2C.
- Click OK, then Finish.
- Reboot the Pi.
- Open a terminal run ```ifconfig``` note down the IP address, under wlan0 after inet is the IP address (e.g. here 192.168.1.22):

```
wlan0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.1.22  netmask 255.255.255.0  broadcast 192.168.1.255
```

Test the Camera
- Connect the camera ribbon cable to port labeled camera on the pi.
- You can open up the camera connector by gently pulling the grey part upwards slightly. 
- Poke the cable into the connector with the blue side of the cable pointing towards the Pi's USB port.
- Push down the grey bit of the connector to lock it in place.
- Don't connect to the display connector at the other end that is very similar!
- In a terminal run ```libcamera-hello -t 0``` a window showing the camera image will pop up.
- If the camera isn't working see [Troubleshooting](https://github.com/LCAS/ROB1002/wiki/Trilobot-Building#pi-camera-v2-not-working) below.

Connect remotley to the pi.
- On laptop connect to MiniRobots WiFi network.
- Open a terminal run ```ssh pi@<ip address>``` OR ```ssh pi@TRILO-XX``` where ```XX``` is the number of the robot e.g. 01, 02...

## 2. Assembly
### Adding the motors and wheels to the main board
To start, you'll need to find the Trilobot main chassis board and remove it from its anti-static bag - this board is the base of your Trilobot and it's where all the action happens. You'll also need all the motor gubbins: two micro metal gearmotors with attached shims, two black plastic motor brackets, two short motor cables, and a pair of orange wheels. The whole set should look like this:

![image](https://github.com/LCAS/ROB1002/assets/6209386/60e10a3d-cee2-44a0-b83d-2d675cdeda02)

Empty out the motor bracket bag. From it take a motor bracket and insert a nut in either side. This can be a tight fit so you may need something (such as a flat-head screwdriver) to help you push the nuts in. Do this for both motor brackets.

![image](https://github.com/LCAS/ROB1002/assets/6209386/3955ab21-38f8-4ef0-9041-76d2eb85f899)

Flip the brackets over and insert the micro metal gearmotors, like so:

![image](https://github.com/LCAS/ROB1002/assets/6209386/427ffb86-6e01-47ae-a1a8-f7a00c33e2b5)

Take the longer of the two screws, and mount each motor onto the underside of the Trilobot main chassis board. The underside is the side of the board with the Trilobot logo and name, not the side with the Raspberry Pi outline.

![image](https://github.com/LCAS/ROB1002/assets/6209386/57c0e18d-8cfb-4b62-a4b2-26fb6c54e207)

You should be left over with a few screws and nuts. This is fine. These are extras in case any go missing :)

Next, take the two short motor cables and plug them in, connecting the motor shims and the main board. Take the two grippy wheels and push them onto the axles of the two motors. These can be quite stiff so might need a bit of force.

![image](https://github.com/LCAS/ROB1002/assets/6209386/980305d0-ec4d-48f4-9c6f-e5ca03d9e323)

### Adding the castor to the main board
That's it for the motors - now it's time to add the castor which acts as the robot's 'rear wheel'. Find the bag with the castor and its associated nuts and bolts, and the round black acrylic spacer.

![image](https://github.com/LCAS/ROB1002/assets/6209386/411c933b-c2be-40a6-a552-c787746c53c9)

Remove the protective film from the spacer. Pop the castor out of its plastic housing - if you're struggling to get a grip a small flathead screwdriver can help with this.

![image](https://github.com/LCAS/ROB1002/assets/6209386/4e0225f9-19d5-4093-b93d-3fb476f95fa4)

Poke the long silver screws that came with the castor and into the plastic housing, like this:

![image](https://github.com/LCAS/ROB1002/assets/6209386/24b479e7-8280-4189-9ca6-28fa7f9519f4)

Slot the spacer over the sticking out ends of the screws.

![image](https://github.com/LCAS/ROB1002/assets/6209386/a3381698-8904-4c62-b0c0-d1034cc52af8)

Then insert the screws through the holes on the underside of the Trilobot main board - you'll see where it's meant to go from the board markings. Take the silver nuts and screw them on to the ends of the screws, then tighten everything up!

![image](https://github.com/LCAS/ROB1002/assets/6209386/de068ac7-7889-4892-9cbb-ae80fbe84f32)

Finally, re-add the castor ball to the housing. This can require some encouragement - you will hear and feel a solid clunk when it is successful.

![image](https://github.com/LCAS/ROB1002/assets/6209386/4c60683d-d95b-471b-8a9a-592a8310c1d9)

Now you have the driving section of your Trilobot assembled!

![image](https://github.com/LCAS/ROB1002/assets/6209386/2598799a-bf48-4f79-85df-c7cf19bdfc3a)

### Preparing your Raspberry Pi camera
For this stage, you will need your Raspberry Pi 4, Raspberry Pi Camera v2, Trilobot camera board, and the rover standoff set.

![image](https://github.com/LCAS/ROB1002/assets/6209386/a3ae9490-a7a2-4f50-8e28-afabffa182bb)

Unbox the Raspberry Pi Camera. It should come with a cable pre-attached.

Grab the Trilobot camera board and feed the camera through its large cutout from the side that says CAMERA CABLE to the side that says CAM.

![image](https://github.com/LCAS/ROB1002/assets/6209386/0a7207d5-5e22-414c-b46d-46843745cbe7)

Lay the camera down, so that its board fits into the hashed area, like so:

![image](https://github.com/LCAS/ROB1002/assets/6209386/865625c4-fb2a-4497-86c0-e876ce416814)

In the rover standoff set you will find some very small M2 nuts and bolts. Use them to attach the camera to the camera board. Do this by inserting the screws from the CAM CABLE side so they stick up out of the front side of the camera.

Make sure the nuts are on the front of the camera and the screws are put through from the back of the camera.

Then, take the M2 nuts and screw them onto the front. You should now have an assembly that looks like this:

![image](https://github.com/LCAS/ROB1002/assets/6209386/88add62d-fc7e-411a-81a2-6131c42f9ba1)

This is what the camera and Pi should look like:

![image](https://github.com/LCAS/ROB1002/assets/6209386/5c3c7f93-b6f1-418f-8307-c52074c5efe8)

### Mounting your Raspberry Pi
For this, you will need the Trilobot chassis assembly, Raspberry Pi 4 assembly, booster header, and the rover standoff set.

![image](https://github.com/LCAS/ROB1002/assets/6209386/e1c67665-5306-470a-8b4b-9fdf3ca9a18b)

From the rover standoff set take 4 of the M2.5 screws and the 4 long standoffs.

![image](https://github.com/LCAS/ROB1002/assets/6209386/d331a7e5-692a-4ada-a452-ec033d145f8a)

Mount the standoffs to the Trilobot main chassis assembly using the screws, so that they are sticking up out of the Raspberry Pi outline.

![image](https://github.com/LCAS/ROB1002/assets/6209386/b472a484-10a7-4142-bc0e-f2c66b0b2970)

Take the booster header and plug it into the matching socket header on the Trilobot main chassis assembly.

![image](https://github.com/LCAS/ROB1002/assets/6209386/ee7cd70b-7d3e-4e26-a6cc-aa60839963e0)

Then take the Raspberry Pi 4, flip it upside down, and plug it into the booster header with the USB and Ethernet ports at the back of the robot. The camera cable should be dangling over the front of Trilobot.

![image](https://github.com/LCAS/ROB1002/assets/6209386/bed61c6c-e6fa-4462-935e-e0d4e17594ba)

To secure the Raspberry Pi 4, take the 4 shorter standoffs from the rover standoff set and attach the ends with the screw threads through the Pi into the standoffs you installed earlier.

![image](https://github.com/LCAS/ROB1002/assets/6209386/fbc1fda8-abd8-4394-9d39-87d457db24c0)

![image](https://github.com/LCAS/ROB1002/assets/6209386/9cd008fc-a816-4940-a8dd-0276f668db08)

### Assembling the front
For this bit, you will need the Trilobot front board, ultrasound sensor, and the Trilobot chassis assembly.

![image](https://github.com/LCAS/ROB1002/assets/6209386/f6758711-6604-4371-9dca-f0a744b8c19e)

Take the ultrasound sensor and insert it into the Trilobot front board, covering the hashed area.

![image](https://github.com/LCAS/ROB1002/assets/6209386/8019f86e-0dff-45a2-81c2-c640c5e49d24)

Then, holding both together, plug the ultrasound sensor into the connector labelled ECHO on the Trilobot main chassis board.

![image](https://github.com/LCAS/ROB1002/assets/6209386/82f5587a-469c-4e11-b328-9511d245800e)

Wiggle the Trilobot front board around until it aligns up with the slots in the PCB and push down.

Once done, your assembly should look like this. Now it has a face!

![image](https://github.com/LCAS/ROB1002/assets/6209386/1d25e0a6-501f-4f03-865f-761c93f6fb94)

Take the camera assembly and insert the bottom tabs into the slots on the main board that are just behind the ultrasound sensor. Push it forward so the camera goes inside the square hole on the Trilobot front board.

![image](https://github.com/LCAS/ROB1002/assets/6209386/b93f189e-bd9d-439f-b35a-f9754dff83de)

![image](https://github.com/LCAS/ROB1002/assets/6209386/dfac53e3-77eb-4fb9-a9cc-f089a000ee37)

### Mounting the battery
Nearly there! For this step, you will need the Trilobot top board, your USB-C power bank, and the two Velcro cable tidies.

![image](https://github.com/LCAS/ROB1002/assets/6209386/5e090d49-c697-4fc0-9dde-28fb78269b2c)

First, you need to choose which side you want of the top board to be visible. We will be showing you with the Trilobot logo side on top (but we're rather fond of the glitzy Triangular pattern side too).

![image](https://github.com/LCAS/ROB1002/assets/6209386/2e52402f-e3c5-490d-a51d-2b46b5bd1d9b)

Take the Velcro cable tidies and the top board. Feed the ties through the long slots from the top side, around the under side, and back up to the top side. We recommend doing this with the soft fabric side facing towards the board, to avoid scratches to it and your battery bank.

![image](https://github.com/LCAS/ROB1002/assets/6209386/0bc6ef80-faf8-493a-b2f2-82807f945ad3)

Now, take your battery bank and place it in between the open Velcro ends on your top side, with the USB-C output facing the front. If you're using the battery bank that's included in the Full Kit, this will have the power button be on the right. The Trilobot logo side of the top board has a handy outline showing where your battery bank should go.

![image](https://github.com/LCAS/ROB1002/assets/6209386/69afda34-3417-44d0-a164-830e28713a68)

Poke the tie ends through the slots and fold them over the battery bank to hold it in place. Be sure to do this tightly so that your battery bank won't slide around as your Trilobot moves.

![image](https://github.com/LCAS/ROB1002/assets/6209386/0921223f-6aec-48ae-b102-063ceb29cc06)

Adding the top
For the last stage you will need the Trilobot chassis assembly, the Trilobot top assembly, the USB-C power cable, and the remaining M2.5 screws from the rover standoff set.

Take the USB-C power cable, and plug one end into your Raspberry Pi 4's power connector.

![image](https://github.com/LCAS/ROB1002/assets/6209386/72dd4139-a00f-4bce-9107-9bf15b3e5c29)

Feed the other end of the cable through the large hole in the underside of the Trilobot top board and line up the front slot with the now vertical front and camera boards.

![image](https://github.com/LCAS/ROB1002/assets/6209386/027f810b-6f18-4903-9e32-57441620943d)

Push the top board down over the front and camera boards to lock them in place. This can be a tight fit, so may require some gentle side-to-side rocking of the top board to push it down. You should be left with something like this.

![image](https://github.com/LCAS/ROB1002/assets/6209386/42b7cc29-0834-4cf1-a934-7e5ae7fe94df)

With that pushed down, feed the excess USB cable down into the gap between the Raspberry Pi 4 and the Trilobot top board.

Finally, take 4 M2.5 screws and screw down the Trilobot top board into the standoffs you installed earlier.

![image](https://github.com/LCAS/ROB1002/assets/6209386/9775b305-9896-44bc-8d4f-aa0371325ee3)

With that done, your Trilobot is now assembled.

![image](https://github.com/LCAS/ROB1002/assets/6209386/bc1eaf6e-0cdc-4ff4-9635-f5cc32d2123c)

Plug in the free USB-C end of the power cable into Trilobot's power bank - this will cause the Pi to start booting.

![image](https://github.com/LCAS/ROB1002/assets/6209386/d50e377c-d294-46e2-9222-d7d9d1590b92)

## 3. Installing the Trilobot Python library
Connect to the Raspberry Pi if not already.

Open up a terminal - click on the terminal icon in the taskbar or find it in the menus.

To download and install the trilobot library run each command separately:
```
wget https://github.com/pimoroni/trilobot-python/archive/refs/tags/v0.0.2.zip
unzip v0.0.2.zip
cd trilobot-python-0.0.2/
sudo ./install.sh
```

This downloads the Trilobot software from Github to your Pi. We then navigate into the folder that the files have been downloaded to and run the installer script to set everything up. It will give you the option to copy the examples to /home/pi/Pimoroni/trilobot , press Y to do that.

After the installer's done its thing, you can delete the downloaded directory to keep everything tidy:
```
sudo rm -r ~/trilobot-python-0.0.2/
sudo rm -r ~/v0.0.2.zip
```

Once everything's installed, it's probably a good idea to reboot again.

### Enable the Pi's I2C Interface
- To allow the Python scripts to interface with the I/O pins enable the I2C Interface.
- Run the Raspberry Pi config  `sudo raspi-config`.
- Navigate to `Interfacing Options`.
- Then `I2C`.
- Then select `Yes` to enable.

## 4. Running your first example
Navigate into the examples folder with:
```
cd ~/Pimoroni/trilobot/examples
```
and type ```ls``` to view a list of them. You can find more details about what each one does in the [examples readme](https://github.com/pimoroni/trilobot-python/tree/main/examples).

To run one, just type ```python3``` and then the name of the example - e.g.
```
python3 flash_underlights.py
```

## 5. Download ROB1002 code
Return to the home directory:
```
cd
```
Open a terminal and run:
```
git clone https://github.com/LCAS/ROB1002.git
```

Navigate to the ROS example scripts package:
```
cd ~/ROB1002/scripts
```

Run one of the scripts, this will make the robot move:
```
python3 movements.py
```

# Troubleshooting
## VNC Not Showing Desktop
```
sudo nano /boot/config.txt
```

Uncomment:
```
hdmi_force_hotplug=1
```

## Pi Camera V2 Not Working
If the camera not working gently push the black connector above the camera into the board, then reboot.

![272237380-865625c4-fb2a-4497-86c0-e876ce416814](https://github.com/LCAS/ROB1002/assets/6209386/2e7e4975-232e-41f2-bd86-2e47daf1915a)

If still not working try:
```
sudo nano /boot/config.txt
```
Add at bottom:
```
dtoverlay=imx219
```

