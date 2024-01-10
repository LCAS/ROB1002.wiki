## Trilobot Raspberry Pi Username and Passsword
The usernames and passwords on the trilobots have been reset.
* Username is pi.
* Password is written underneath.
* IP and computer name are written underneath.

Please make sure you have created a GitHub account and installed VS code as detailed [here](https://github.com/LCAS/ROB1002/wiki/GitHub-&-VS-Code).

Its always a good idea to update the software on the Pi.
When SSHed into the pi run:
* ```sudo apt update```
* ```sudo apt upgrade```

## Ultrasonic Sensor

Look at the example script [distance_lights.py](https://github.com/LCAS/ROB1002/blob/main/scripts/distance_lights.py).

The distance (cm) can be obtained from the ultrasonic sensor using the function, ```tbot.read_distance()``` as used in this [line](https://github.com/LCAS/ROB1002/blob/main/scripts/distance_lights.py#L62C5-L62C36).

Try running the script, the distance from the ultrasonic sensor will be printed to the terminal and the robot's light will change depending on the distance. 20cm yellow, 80cm yellow/green and 100cm green.

## Raspberry Pi Camera
SSH into your Pi and install Raspberry Pi desktop.

Install [VNC Viewer](https://www.realvnc.com/en/connect/download/viewer/) on your computer to remotely access your Pi.
1. Click on File, new connection.
2. Under VNC server enter your Pi's hostname, click OK.

![image](https://github.com/LCAS/ROB1002/assets/6209386/889709a1-2681-49b9-9427-e0a63c53100c)

3. Double click on the connection icon with your Pi's hostname.
4. If an encryption error pops up click continue.
5. Enter your Pi's user name and password.
6. It should now show your Pi's desktop.

### Test the camera

In VNC viewer open a terminal.

![image](https://github.com/LCAS/ROB1002/assets/6209386/d8faadfd-95f0-425d-8a72-59054ebc15b5)

Run ```libcamera-hello -t 0``` a live camera image should now show.

## OpenCV 
[OpenCV](https://opencv.org/) is an open source computer vision library we are going to use with the trilobots.
1. OpenCV should already be installed to check in your Pi's terminal run:
- ```python```
- ```import cv2```
- ```cv2.__version__```

This should print the version of OpenCV installed.
Press Ctrl D then Ctrl C to exit Python.

2. If OpenCV is not installed, in your Pi's terminal run:
- ```sudo apt update```
- ```sudo apt upgrade```
- ```sudo apt install python3-opencv```

3. Check OpenCV is installed.

This should print the version of OpenCV installed.
Press Ctrl D then Ctrl C to exit Python.

Now OpenCV is installed you can run some  example scripts.
- [opencv_live_greyscale.py](https://github.com/LCAS/ROB1002/blob/main/scripts/opencv_live_greyscale.py) shows the live camera view but converted to grey scale.
- [opencv_colour_detect.py](https://github.com/LCAS/ROB1002/blob/main/scripts/opencv_colour_detect.py) draws contours around chosen colour objects, you will need to change the values in [these lines](https://github.com/LCAS/ROB1002/blob/main/scripts/opencv_colour_detect.py#L27-L29) to change the colour detected.
- [opencv_colour_chasing.py](https://github.com/LCAS/ROB1002/blob/main/scripts/opencv_colour_chasing.py) this makes the robot spin on the spot to follow a coloured object, again you will need to change [these lines](https://github.com/LCAS/ROB1002/blob/main/scripts/opencv_colour_chasing.py#L39-L41) to suit other colours.

![image](https://github.com/LCAS/ROB1002/assets/6209386/6cd1f7eb-e90c-4a65-9e8c-e4800e3cbfbe)

## HSV Colour Space
- Hue (0 - 179) - Colour (Red, Green...)
- Saturation (0 - 255) - How grey/dull the colour is.
- Value (0 - 255) - Brightness 

![OpenCV HSV Colour](https://github.com/LCAS/ROB1002/assets/6209386/bc99b93f-e3f5-4141-9166-7c823ddc60e0)





