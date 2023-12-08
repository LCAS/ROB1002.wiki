Please make sure you have created a GitHub account and installed VS code as detailed [here](https://github.com/LCAS/ROB1002/wiki/GitHub-&-VS-Code).

## Ultrasonic Sensor

Look at the example script [distance_lights.py](https://github.com/LCAS/ROB1002/blob/main/scripts/distance_lights.py).

The distance (cm) can be obtained from the ultrasonic sensor using the function, ```tbot.read_distance()``` as used in this [line](https://github.com/LCAS/ROB1002/blob/main/scripts/distance_lights.py#L62C5-L62C36).

Try running the script, the distance from the ultrasonic sensor will be printed to the terminal and the robot's light will change depending on the distance. 20cm yellow, 80cm yellow/green and 100cm green.

## Raspberry Pi Camera
SSH into your Pi and install Raspberry Pi desktop.

```sudo apt install xserver-xorg raspberrypi-ui-mods```

```sudo raspi-config```
1. System Options
2. Boot Auto Login
3. Desktop Autologin
4. Finish
5. Reboot

Install X11VNC

```sudo apt install x11vnc```

```x11vnc -display :0 -usepw -listen 0.0.0.0 -d```

Install [VNC Viewer](https://www.realvnc.com/en/connect/download/viewer/) to remotely access your Pi.
1. Click on File, new connection.
2. Under VNC server enter your Pi's hostname, click OK.
3. Double click on the connection icon with your Pi's hostname.
4. Enter your Pi's user name and password.
5. It should now show your Pi's desktop.

In VNC viewer open a terminal.
Run ```libcamera-hello -t 0``` a live camera image should now show.

Install PiCamera2

```sudo apt install python3-picamera2```

## OpenCV 
[OpenCV](https://opencv.org/) is an open source computer vision library we are going to use with the trilobots.
1. Check OpenCV is already installed in your Pi's terminal run:
- ```python```
- ```import cv2```
- ```cv2.__version__```

This should print the version of OpenCV installed.
Press Ctrl D then Ctrl C to exit Python.

2. If OpenCV is not installed, in your Pi's terminal run:
- ```sudo apt update```
- ```sudo apt upgrade```
- ```sudo apt install python3-opencv```

3. Check OpenCV is installed:
- ```python```
- ```import cv2```
- ```cv2.__version__```

This should print the version of OpenCV installed.
Press Ctrl D then Ctrl C to exit Python.

Now OpenCV is installed you can run some  example scripts.
- [opencv_live_greyscale.py](https://github.com/LCAS/ROB1002/blob/main/scripts/opencv_live_greyscale.py) shows the live camera view but converted to grey scale.
- [opencv_colour_detect.py](https://github.com/LCAS/ROB1002/blob/main/scripts/opencv_colour_detect.py) draws contours around chosen colour objects, you will need to change the values in [these lines](https://github.com/LCAS/ROB1002/blob/main/scripts/opencv_colour_detect.py#L27-L29) to change the colour detected.
- [opencv_colour_chasing.py](https://github.com/LCAS/ROB1002/blob/main/scripts/opencv_colour_chasing.py) this makes the robot spin on the spot to follow a coloured object, again you will need to change [these lines](https://github.com/LCAS/ROB1002/blob/main/scripts/opencv_colour_chasing.py#L39-L41) to suit other colours.

![image](https://github.com/LCAS/ROB1002/assets/6209386/6cd1f7eb-e90c-4a65-9e8c-e4800e3cbfbe)







