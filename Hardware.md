# Pixhawk
The Pixhawk is a piece of hardware that stores Ardupilot, a piece of auto pilot software that directly controls the vehicle. Think of it as a central hub, it has complete control over the vehicle. It can read in data from it's sensors, GPS, compass, and accelerometer, and othe devices can read in said data. It can also read in Mavlink messages and executes the appropriate action. As of now, the Pixhawk runs on Ardupilot v. 3.7.0 (Coptor), however due to the nature of the VTOL, that may change to handle the hover and free-flight mode.

## Pixhawk ports
![Pixhawk Ports](http://ardupilot.org/dev/_images/RaspberryPi_Pixhawk_wiring1.jpg)
The only connection that matters for Software Devs is the Telem2 port. This port acts as a connection between the Raspberry Pi and the Pixhawk, allowing data to be passed between both points of connection. Currently, there are plans to power the Raspberry Pi via this port, however the Raspberry Pi is currently being powered via micro-usb connection. Before running your script, ensure that the orientation of the connector from the Telem2 to raspberry pi is correct.

## Setting up the Pixhawk
Everything you need to setup the Raspberry Pi will be detailed in [this link](http://ardupilot.org/dev/docs/raspberry-pi-via-mavlink.html). You will have to download a ground station in order to access the Pixhawk. We will be using QGroundControl. In order to connect the Pixhawk to the Q Ground Control, use a usb from computer to micro-usb (port is on the side of the Pixhawk). If there are calibration errors for the compass or accelerometer, you can correct them in the ground station by clicking on Vehicle Setup (three gears). To change system variables on the Pixhawk, go to Parameters under Vehicle Setup. 

# Raspberry Pi
The raspberry pi is a miniature computer that acts as a companion vehicle to the vehicle. This is where all of the python scripts that are being developed in this repo will be stored. 

## Setting up the Raspberry Pi
Everything you need to set up the Raspberry Pi will be detailed in [this link](http://ardupilot.org/dev/docs/raspberry-pi-via-mavlink.html). Make sure that you have the APSync image written into the micro-sd card in your raspberry pi. Also, the **Disable the OS control of the serial port** step is for an outdated version of raspberry pi, the setting for OS control will be in *Interfacing Options*. To ensure that your environment is set up, make sure that you are running python2.7 in the raspberry pi. To install the necessary modules, there will be a requirements.txt file (has not yet been made) in this repository, where you will have to run the command 

`pip install -r requirements.txt`

This will install everything you need for python to run VTOL code properly. 

# Spektrum DX8 Controller
Controls the vehicle. Requires that the vehicle is in 'Stabilize Mode' (look at ____ for more information about modes). Contains an offboard switch to change the mode of the vehicle. To change what mode each switch position corresponds to, connect to Q Ground Control and change the settings in Flight Modes under Vehicle State.