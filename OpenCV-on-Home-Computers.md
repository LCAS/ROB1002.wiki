We make no guarantees that OpenCV will work on home computers!

1. Install Python3 make sure its Python3.
2. Install OpenCV.
3. Test the webcam.

## Ubuntu/Linux
### Python
1. Check python is already installed run:
* ```python --version``` 
* If this returns something like ```Python 3.9.2``` python is already installed.

2. If python is not installed run:
* ```sudo apt update```
* ```sudo apt install python```

3. Check again that python is installed.

### OpenCV
1. Check OpenCV is already installed run:
* ```python```
* ```import cv2```
* ```cv2.__version__```
* If this returns something like ```'4.8.0'``` OpenCV is already installed.

2. If OpenCV is not installed run
* ```sudo apt update```
* ```sudo apt upgrade```
* ```sudo apt install python3-opencv```

3. Check again that OpenCV is installed.



## Windows
### Python
1. Check python is already installed run:
* ```python --version``` 
* If this returns something like ```Python 3.9.2``` python is already installed.

2. If python is not installed:
* Go to the [python website](https://www.python.org/downloads/windows/).
* Click on "Latest Python 3 Release - Python 3.X.X."
* Download and install the latest python3 release (files are at the bottom for various operating systems).

3. Once installed check again that python is installed.

### OpenCV
1. Check OpenCV is already installed run:
* ```python```
* ```import cv2```
* ```cv2.__version__```
* If this returns something like ```'4.8.0'``` OpenCV is already installed.

2. If OpenCV is not installed run:
* ```sudo apt update```
* ```sudo apt upgrade```
* ```sudo apt install python3-opencv```

3. Check again that OpenCV is installed.

## MAC
### Python
1. Check python is already installed run:
* ```python --version``` 
* If this returns something like ```Python 3.9.2``` python is already installed.

2. If python is not installed:
* Go to the [python website](https://www.python.org/downloads/macos/) 
* Click on "Latest Python 3 Release - Python 3.X.X."
* Download and install the latest python3 release (files are at the bottom for various operating systems).

3. Once installed check again that python is installed.

### OpenCV
1. Check OpenCV is already installed run:
* ```python```
* ```import cv2```
* ```cv2.__version__```
* If this returns something like ```'4.8.0'``` OpenCV is already installed.

2. If OpenCV is not installed run:
* ```sudo apt update```
* ```sudo apt upgrade```
* ```sudo apt install python3-opencv```

3. Check again that OpenCV is installed.

## Test the Webcam
The code on the module GitHub is designed for Raspberry Pis.

An example to show a webcam using OpenCV, save as a python .py file and run.
This may not run on all computers and all webcams if this doesn't work try looking online how to show your webcam.
To stop code running ```CTRL C``` or press ```q``` if that part is in the code.

```
import cv2

# Open the default camera (camera index 0)
cap = cv2.VideoCapture(0)

# Check if the camera opened successfully
if not cap.isOpened():
    print("Error: Could not open camera.")
    exit()

# Loop to continuously capture and display frames
while True:
    # Capture frame-by-frame
    ret, frame = cap.read()

    # Check if the frame was captured successfully
    if not ret:
        print("Error: Could not read frame.")
        break

    # Display the frame in a window
    cv2.imshow('Webcam', frame)

    # Break the loop if the 'q' key is pressed
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

# Release the camera and close the window
cap.release()
cv2.destroyAllWindows()
```