# Trilobot Building Instructions
Adapted from [Trilobot instructions](https://learn.pimoroni.com/article/assembling-trilobot).

## 1. Raspberry Pi
The micro SD card should already have Pi OS installed, connect a mini HDMI cable to a monitor and set up username, password wifi network.
- Username: pi
- Password: Name1234
- WiFi network: MiniRobots
- WiFi password: firstghost78

Config Settings
- Open a terminal and enter ```sudo raspi-config``` to open the Raspberry Pi config settings.
- Under Interfacing Options enable SSH, VNC, Camera and I2C.
- Reboot the Pi.
- Open a terminal run ```ifconfig``` note down the IP address.

Test the Camera
- Connect the camera ribbon cable to port labeled camera on the pi.
- In a terminal run ```libcamera-still -o test.jpg``` a window showing the camera image show show for 5 seconds.

Connect remotley to the pi.
- On laptop connect to MiniRobots WiFi network.
- Open a terminal run ```ssh pi@<ip address>```.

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




