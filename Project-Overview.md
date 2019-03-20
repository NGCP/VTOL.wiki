Northrop Grumman Collaboration Project solves a search-and-rescue mission with autonomous vehicles developed from Cal Poly SLO and Cal Poly Pomona collaborating together. The goal of the mission is simply to deliver a care package to a target. We deliberately complicate this simple goal to involve multiple vehicles from both campuses in collaboratively delivering the care package.

The VTOL is an aerial vehicle that can take off vertically as a quadcopter and transition into a fixed wing aircraft upon reaching altitude. This vehicle hosts a Raspberry Pi which has access to the vehicle's control system, enabling autonomous flight. The VTOL software team develops the autonomous software that runs on this vehicle.

In the context of NGCP's search-and-rescue mission, the VTOL identifies the GPS locations of the target and the bullseye in which the care package will be dropped to. The VTOL then sends the location of the bullseye to Pomona's UAV and both locations to Pomona's UGV (Unmanned Ground Vehicle). The UAV drops the care package onto the bullseye and the UGV drives to the care package, picks it up, and brings it to the target. In summation, the VTOL is focused on searching and identification rather than object manipulation.

The VTOL team develops and maintains two vehicles to accomplish this purpose. **Quick Scan** performs an initial scan of the entire search area. It takes images throughout this scan with a downward-facing camera and pieces them together using **Image Stitching** to create a full map of the search area.
![Image Stitching](https://www.pyimagesearch.com/wp-content/uploads/2016/01/bryce_result_02.jpg)
Image stitching example

Quick Scan then scans this map for **points of interest**. A point of interest (POI) is something that looks like a target, payload, or obstacle. POIs can be false positives and need to be verified via a detailed search. The quick scan communicates the locations of these POIs over radio to **Mission Control**, a web application running on the ground. Mission Control then distributes these POIs to detailed search vehicles.

**Detailed Search** is a quadcopter and the second vehicle developed by the VTOL team. Detailed Search flies directly to each POI and hovers over it to perform a more detailed computer vision scan of the POI. This scan search verifies whether the POI is a false positive and finds descriptive features about the POI (length/width/height).

Quick Scan and Detailed Search are both developed in this repository and will possibly share some overlapping code in the form of helper functions.