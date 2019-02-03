In order to run quick_scan().py, there are a few dependencies we need to install beforehand. 

## Python 2.7

This is the version of Python we use. You can access the download page [here](https://www.python.org/download/releases/2.7/).

## DroneKit

DroneKit allows us communicate with the vehicle over MAVLink and helps us get parameters like state information, vehicle movement, etc. You can find documentation [here](http://python.dronekit.io/about/overview.html). 

To install, run `sudo pip install dronekit`, and ensure you're downloading using Python 2.7, not Python 3.

You also need the DroneKit simulator, dronekit_sitl: `sudo pip install dronekit_sitl`

## NGCP's Xbee Python Library

The Digi XBee Python library allows us to interact with our XBee radios. Find more information about it [here](https://github.com/digidotcom/python-xbee). Note that we use a custom version that is compatible with Python 2.

To install, run `pip install ngcp-xbee`.

## pySerial

pySerial helps automatically select the appropriate backend for the serial port running Python. Find more information about pySerial [here](https://github.com/pyserial/pyserial). 

To install, run `pip install pyserial`. 

## OpenCV 3 for Python

OpenCV is our computer vision library for the vehicle. Find more information [here](https://docs.opencv.org/3.4.1/). 

To install, find the download link [here](https://www.opencv.org/opencv-3-4-1.html). 

## pymavlink

pymavlink is a Python implementation of the MAVLink protocol, and you can find documentation [here](http://ardupilot.org/dev/docs/mavlink-commands.html). 

To install, run `sudo pip2 install -U pymavlink`. It's recommended to be used in Python 2, and not Python 3. 

## mavproxy 1.6.1

MAVProxy is a GC for UAV's. Find more information about it [here](https://ardupilot.github.io/MAVProxy/html/index.html). 

To install, refer to [this installation page](https://ardupilot.github.io/MAVProxy/html/getting_started/download_and_installation.html). It has several dependencies - `wxPython`, `gnureadline`, `billiard`, `numpy pyparsing`. 

## typing
`pip install typing`
