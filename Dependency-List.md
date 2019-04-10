In order to run quick_scan.py, there are a few dependencies we need to install beforehand. 

## Python 2.7

This is the version of Python we use. You can access the download page [here](https://www.python.org/download/releases/2.7/).

## DroneKit

DroneKit allows us communicate with the vehicle over MAVLink and helps us get parameters like state information, vehicle movement, etc. You can find documentation [here](http://python.dronekit.io/about/overview.html). 

To install, run `sudo pip install -Iv https://files.pythonhosted.org/packages/59/7d/d5ecb8151be29234ffc2eb49c2afb2ca1db9c9307e2ef3e9c1b81c6e57f9/dronekit-2.9.1.tar.gz`, and ensure you're downloading using Python 2.7, not Python 3.

You also need the DroneKit simulator, dronekit_sitl: `sudo pip install -Iv https://files.pythonhosted.org/packages/d2/ff/967e87ac5ac09cea5cdb5bbca5b48a24f695d6e583deb26f7ecf491fb884/dronekit_sitl-3.2.0.tar.gz`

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

# Tools

Here are the tools that we use for development. They may or may not be necessary depending on what you're working on. The team lead should be familiar with every tool.

## 3DR Solo mobile app

## QGroundControl

## XCTU

## FlightGear simulator
