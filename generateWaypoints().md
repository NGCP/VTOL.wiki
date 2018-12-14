## generateWaypoints()

`generateWaypoints()` generates the waypoints for the mission. It is based on two things: motion following an Archimedean spiral, and that images taken from the raspicam have a 25% vertical overlap, calculated from its vertical field of view. Its flight path looks like this, with raspicam bounding boxes indicated:

![Archimedean spiral with overlap](https://i.imgur.com/eRcUZi5.png)

Once the distance between coils of the spiral is calculated (through the 25% vertical overlap), waypoints are generated every pi/8 radians and stored as coordinates in NED and LLA. 