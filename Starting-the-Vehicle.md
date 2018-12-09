# Environment
## Python
Make sure that when you execute python, that you are running python2.7 and that you have installed all of the modules detailed in the modules wiki page.

## buad rate
Whether you are simulating or not, you have to specify baud rate [click here](http://ardupilot.org/dev/docs/raspberry-pi-via-mavlink.html) for a more in-depth definition of baud rate. You can see what buad rate the pixhawk is currently set to (for Serial 0) by looking up it's parameters in Q Ground Control. If they don't match, then you won't be able to establish a connection with the Pixhawk.

# Hardware

## telem2 wires

Make sure that the connector connected to the telem2 wires is in it's correct orientation. If they aren't, the raspberry pi won't be able to establish a connection with the Pixhawk. In order to make sure that there is a proper connection established between the raspberry pi and the Pixhawk, execute this:
`
sudo -s
mavproxy.py --master=/dev/serial0 --baudrate 57600 --aircraft MyCopter
`
if the baudrate for the pixhawk on serial0 is 57600, change if necessary. Your terminal should look like this: ![this](http://ardupilot.org/dev/_images/RaspberryPi_ArmTestThroughPutty.png). Look [here](http://ardupilot.org/dev/docs/raspberry-pi-via-mavlink.html) for a more detailed explanation of connectin the raspberry pi to the pixhawk.

## Pixhawk Colors
Click [here](http://ardupilot.org/dev/docs/raspberry-pi-via-mavlink.html) to see what the colors mean. 

## Misc.
If you want to perform a motor test, make sure that the rotors are off and the dx8 radio is turned on and the hardware safety switch has been turned off (hold the blinking red button).

If the Pixhawk is blinking green by now, the drone should be ready to fly.