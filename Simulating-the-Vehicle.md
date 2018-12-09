# Hardware

The only hardware you need for simulating your vehicle is your laptop.

# Software
We will be using dronekit-sitl to simulate a vehicle. In order to simulate the vehicle, you need to run at least three commands. 

Instantiating a 'vehicle': <br/><br/>
`dronekit-sitl copter --home=35.9835973,-95.8742309,0,180 --model=quad`

Running mavproxy: <br/><br/>
`mavproxy.py --master tcp:127.0.0.1:5760 --out udp:127.0.0.1:14551 --out udp:127.0.0.1:14550`

Running your script: <br/><br/>
`python {script_name} --connect udp:127.0.0.1:14551`

If you want to use a ground station to visualize your simulator, connect on udp port 14551. Since there is no physical connection being established, baud rate is not necessary to simulate vehicles.