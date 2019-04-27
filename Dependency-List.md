In order to run quick_scan.py, there are a few dependencies we need to install beforehand. 

## Python 2.7

This is the version of Python we use. You can access the download page [here](https://www.python.org/download/releases/2.7/).

## DroneKit

DroneKit allows us communicate with the vehicle over MAVLink and helps us get parameters like state information, vehicle movement, etc. You can find documentation [here](http://python.dronekit.io/about/overview.html). 

To install, run `sudo pip install dronekit`, and ensure you're downloading using Python 2.7, not Python 3.

You also need the DroneKit simulator, dronekit_sitl: `sudo pip install dronekit-sitl`

## NGCP's Xbee Python Library

We use a modified version of Digi's XBee Library. You can install it with `pip install ngcp-xbee`.

The API of this library is identical to Digi's library, so you can refer to Digi's [documentation](https://github.com/digidotcom/python-xbee).



## pySerial

pySerial helps automatically select the appropriate backend for the serial port running Python. Find more information about pySerial [here](https://github.com/pyserial/pyserial). 

To install, run `pip install pyserial`. 

## OpenCV 3 for Python

OpenCV is our computer vision library for the vehicle. Find more information [here](https://docs.opencv.org/3.4.1/). 

To install, run `pip install opencv-python` 

## pymavlink

pymavlink is a Python implementation of the MAVLink protocol, and you can find documentation [here](http://ardupilot.org/dev/docs/mavlink-commands.html). 

To install, run `sudo pip2 install -U pymavlink`. It's recommended to be used in Python 2, and not Python 3. 

## mavproxy 1.6.1

MAVProxy is a GC for UAV's. Find more information about it [here](https://ardupilot.github.io/MAVProxy/html/index.html). 

To install, refer to [this installation page](https://ardupilot.github.io/MAVProxy/html/getting_started/download_and_installation.html). It has several dependencies - `wxPython`, `gnureadline`, `billiard`, `numpy pyparsing`. 

## typing
`pip install typing`

## msgpack
Used for compressing and decompressing JSON messages to/from GCS.
`pip install msgpack`

# Tools

Here are the tools that we use for development. They may or may not be necessary depending on what you're working on. The team lead should be familiar with every tool.

## 3DR Solo mobile app

## QGroundControl

## XCTU

## FlightGear simulator
