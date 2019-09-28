In order to run quick_scan.py, there are a few dependencies we need to install beforehand. 

## Python 3.7

This is the version of Python we use. You can access the download page [here](https://www.python.org/downloads/).

## DroneKit

DroneKit allows us communicate with the vehicle over MAVLink and helps us get parameters like state information, vehicle movement, etc. You can find documentation [here](https://dronekit-python.readthedocs.io/en/latest/about/overview.html). 

To install, run `pip3 install dronekit --user`, and ensure you're downloading using Python 3.7, not Python 2.

You also need the DroneKit simulator, dronekit_sitl: `pip3 install dronekit-sitl --user`

## NGCP's Xbee Python Library

We use the Digi-XBee Library. You can install it with `pip3 install digi-xbee`.

The API of this library is identical to Digi's library, so you can refer to Digi's [documentation](https://github.com/digidotcom/python-xbee).



## pySerial

pySerial helps automatically select the appropriate backend for the serial port running Python. Find more information about pySerial [here](https://github.com/pyserial/pyserial). 

To install, run `pip3 install pyserial`. 

## OpenCV 3 for Python

OpenCV is our computer vision library for the vehicle. Find more information [here](https://docs.opencv.org/3.4.1/). 

To install, run `pip3 install opencv-python` 

## pymavlink

pymavlink is a Python implementation of the MAVLink protocol, and you can find documentation [here](http://ardupilot.org/dev/docs/mavlink-commands.html). 

To install, run `pip3 install --user pymavlink`.

## mavproxy 1.6.1

MAVProxy is a GC for UAV's. Find more information about it [here](https://ardupilot.github.io/MAVProxy/html/index.html). 

To install, refer to [this installation page](https://ardupilot.github.io/MAVProxy/html/getting_started/download_and_installation.html). It has several dependencies - `wxPython`, `gnureadline`, `billiard`, `numpy pyparsing`. 

## typing
`pip3 install typing`

## msgpack
Used for compressing and decompressing JSON messages to/from GCS.

`pip3 install msgpack`

# Tools

Here are the tools that we use for development. They may or may not be necessary depending on what you're working on. The team lead should be familiar with every tool.

## 3DR Solo mobile app

## QGroundControl

## XCTU

## FlightGear simulator
