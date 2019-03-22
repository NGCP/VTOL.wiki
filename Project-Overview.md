Northrop Grumman Collaboration Project solves a search-and-rescue mission with autonomous vehicles developed from Cal Poly SLO and Cal Poly Pomona collaborating together. The goal of the mission is simply to deliver a care package to a target. We deliberately complicate this simple goal to involve multiple vehicles from both campuses in collaboratively delivering the care package.

The VTOL is an aerial vehicle that can take off vertically as a quadcopter and transition into a fixed wing aircraft upon reaching altitude. This vehicle hosts a Raspberry Pi which has access to the vehicle's control system, enabling autonomous flight. The VTOL software team develops the autonomous software that runs on this vehicle.

In the context of NGCP's search-and-rescue mission, the VTOL identifies the GPS locations of the target and the bullseye in which the care package will be dropped to. The VTOL then sends the location of the bullseye to Pomona's UAV and both locations to Pomona's UGV (Unmanned Ground Vehicle). The UAV drops the care package onto the bullseye and the UGV drives to the care package, picks it up, and brings it to the target. In summation, the VTOL is focused on searching and identification rather than object manipulation.

The VTOL team develops and maintains two vehicles to accomplish this purpose. **Quick Scan** flies throughout the search area and conducts an initial computer vision scan. It takes images throughout this scan with a downward-facing camera and pieces them together using **Image Stitching** to create a full map of the search area.

![](https://i.imgur.com/010FtcH.png)

![](https://i.imgur.com/gmU8uQV.png)

It also scans for objects that are potentially the bullseye or target, called **points of interest**.

These points of interest are then sent via radio to **Detailed Search**. Detailed Search is another program that the VTOL can run. In other words, it is another role VTOL role. Detailed Search flies directly to each POI and hovers over it to perform a more detailed computer vision scan of the POI. This scan search verifies whether the POI is a false positive and finds descriptive features about the POI (length/width/height).

![](https://i.imgur.com/qyFtqcq.png)

Quick Scan and Detailed Search are both developed in this repository and will possibly share some overlapping code in the form of helper functions. Depending on the needs of the mission and what hardware is available, we can either have one VTOL perform quick scan and then switch to detailed search or two VTOLs - one dedicated to quick scan and one dedicated to detailed search.

Additionally, detailed search is intended to be able to navigate without GPS. Whenever the detailed search vehicle needs to find it's location, it will take a picture and compare that with the overall map that quick scan created. Based on this comparison (called "template matching" in computer vision), the location of the vehicle in a pixel coordinate system is known. Conversions between GPS coordinates and pixel coordinates can be done using trigonometry if the center GPS location of the map is known.

![](https://i.imgur.com/QGg48Qp.jpg)
Left - the overall map and identified location of detailed search

Right - the image that detailed search takes.