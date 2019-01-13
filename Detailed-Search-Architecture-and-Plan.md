## Overall Architecture

<img src="https://i.imgur.com/AYdPvIQ.png" height="282" width="482">

## Detailed Search Architecture

```
parse_configs()
setup_xbee()
start autonomy and CV threads

detailed_search_autonomy.autonomy()
    comms_simmulated() 
    or 
    set callback function and update_status thread
    wait for start mission message from Mission Control
    while not end_mission:
        if POI_queue not empty
            move_to_poi()
            set AutonomyToCV.initiate_CV to true
            orbit_POI()
            poll CVToAutonomy.extracted_object until not none
            communicate CVToAutonomy.extracted_object to mission control / store point and extracted object
            set CVToAutonomy.extracted_object to none
            consume point from POI queue
    end mission (return and land)

detailed_search_CV.CV()
    while not end_mission:
        if initiate_CV true
            take pictures
            feature extraction and recognition 
            set CVToAutonomy.extracted_object w/ POIobject 
            set AutonomyToCV.initiate_CV to false
```

## Plan to Complete: 
1. refactor into separate quick scan and detailed search autonomy and CV files
    1. AutonomyToCV, CVToAutonomy objects passed to both threads for communication
    2. initiate_CV needs to be an attribute in AutonomyToCV object 
    3. extracted_object needs to be an attribute in CVToAutonomy
    4. detailed_search_autonomy.py needs to contain global variable POI_queue  
2. parse_configs() - done
3. setup_xbee() - done
4. comms_simmulated() - done
5. callback function  
6. update_thread() - done (maybe to be called update_status())
7. move_to_POI() - move to lat,lon of POI
8. orbit_POI() - move around POI
9. update_POI() - send Mission Control JSON of scanned object
10. CV team will take care of CV functions
11. establish final architecture with completed functions
