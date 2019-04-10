## If hover, transition, and fixed wing flight work in a manual flight test:

1. The Raspberry Pi is plugged into the Pixhawk in the appropriate way. If you unplug them, put them back in the same way.

Image if you forget:

![](https://scontent-lax3-1.xx.fbcdn.net/v/t1.15752-0/p280x280/56821248_2603677239908137_2478572227193208832_n.jpg?_nc_cat=106&_nc_oc=AQlZoOm_CceMvT23rr8piG9rQesEka1RoGHxOrJeyP_1be8aqrbtZCyepRyTLRf8dik&_nc_ht=scontent-lax3-1.xx&oh=d4853163164d9dcbee48c9219a5fe2a0&oe=5D437DBF)

2. Turn the RC controller on, power the VTOL, and ensure that the pixhawk is flashing green. 

3. Place the VTOL anywhere on the flight range.

4. When you are ready, power the Raspberry Pi through its micro USB port. The VTOL will begin flight in 20 seconds after powering the raspberry pi as long as you don't change the flight mode on the RC controller.

5. The VTOL will autonomously takeoff to 25 meters, transition, and fly in a spiral pattern with a 50 meter radius. It will fly a bit past the safety barriers but that is expected behavior.

6. To override the autonomy, change the flight mode on the RC controller.

## If something does not work in the manual flight test:

Take the propellers off, plug the raspberry pi into the pixhawk, wait for the pixhawk to flash green, then power the raspberry pi on. Wait a minute to verify that the motors spin. This will let me know whether the raspberry pi can successfully connect to the vehicle and control it.