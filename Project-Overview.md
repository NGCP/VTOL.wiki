Northrop Grumman Collaboration Project solves a search-and-rescue mission with multiple autonomous vehicles developed from Cal Poly SLO and Cal Poly Pomona collaborating together. The goal of the mission is simply to deliver a care package to a target. 

Pomona's UAV team handles dropping the care package into the search area and Pomona's UGV creates a ground vehicle that picks up this care package and delivers it to the target. The purpose of the VTOL team is to scan the search area to locate the target, the payload drop zone, and any obstacles in the way of Pomona's UGV.

The VTOL team develops and maintains two vehicles to accomplish this purpose. **Quick Scan** performs an initial scan of the entire search area. It takes images throughout this scan with a downward-facing camera and pieces them together using **Image Stitching** to create a full map of the search area.
![Image Stitching](https://www.pyimagesearch.com/wp-content/uploads/2016/01/bryce_result_02.jpg)
Image stitching example

Quick Scan then scans this map for **points of interest**. A point of interest (POI) is something that looks like a target, payload, or obstacle. POIs can be false positives and need to be verified via a detailed search. The quick scan communicates the locations of these POIs over radio to **Mission Control**, a web application running on the ground. Mission Control then distributes these POIs to detailed search vehicles.

**Detailed Search** is a quadcopter and the second vehicle developed by the VTOL team. Detailed Search flies directly to each POI and hovers over it to perform a more detailed computer vision scan of the POI. This scan search verifies whether the POI is a false positive and finds descriptive features about the POI (length/width/height).

Quick Scan and Detailed Search are both developed in this repository and will possibly share some overlapping code in the form of helper functions.