Format for the messages to be accepted by GCS


1. All messages shall be in proper and valid JSON formatting.
2. All messages shall be identified by a "type" field
3. All messages shall contain the required information for the given type.

Messages not conforming to the spec will be discarded, and the sender will be notified
of bad input.

# Message types

## From GCS -> Vehicles


### Start message formatting:
{  
    &nbsp;&nbsp;&nbsp;&nbsp;type: 'start',  
    &nbsp;&nbsp;&nbsp;&nbsp;vehicleType: // string with the vehicle type,  
    &nbsp;&nbsp;&nbsp;&nbsp;searchArea:  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{  
            &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;// Changes based on vehicle type  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}    
}  
- Start shall require an 'ack' response and will be continued to be sent until acknowledged
- For multirotor, searchArea will contain a point and two radii (one inner, one outer)


### Pause message formatting: 
{  
    &nbsp;&nbsp;&nbsp;&nbsp;type: 'pause',  
    &nbsp;&nbsp;&nbsp;&nbsp;replyRequest: #Boolean // if true, GCS will continue sending message until a response arrives  
}
- Pause shall require an 'ack' response and will be continued to be sent until acknowledged


### Resume message formatting:
{  
    &nbsp;&nbsp;&nbsp;&nbsp;type: 'resume',  
    &nbsp;&nbsp;&nbsp;&nbsp;replyRequest: #Boolean // if true, GCS will continue sending message until a response arrives  
}
- Resume shall require an 'ack' response and will be continued to be sent until acknowledged


## From Vehicle -> GCS

### Update message formatting
{  
    &nbsp;&nbsp;&nbsp;&nbsp;type: 'update',  
    &nbsp;&nbsp;&nbsp;&nbsp;vehicleType: // string with the vehicle type,  
    &nbsp;&nbsp;&nbsp;&nbsp;lat: // latitude,  
    &nbsp;&nbsp;&nbsp;&nbsp;lng: // longitude,  
    &nbsp;&nbsp;&nbsp;&nbsp;heading: // OPT, vehicle heading,  
    &nbsp;&nbsp;&nbsp;&nbsp;battery: // OPT, battery level  
}

### POI message formatting
{  
    &nbsp;&nbsp;&nbsp;&nbsp;type: 'POI',  
    &nbsp;&nbsp;&nbsp;&nbsp;vehicleType: // string with the vehicle type,  
    &nbsp;&nbsp;&nbsp;&nbsp;lat: // latitude,  
    &nbsp;&nbsp;&nbsp;&nbsp;lng: // longitude  
}
- POIs shall require an 'ack' response and will be continued to be sent until acknowledged


## Complete message formatting
{  
    &nbsp;&nbsp;&nbsp;&nbsp;type: 'complete',  
    &nbsp;&nbsp;&nbsp;&nbsp;vehicleType: // string with the vehicle type,  
}
- Complete shall require an 'ack' response and will be continued to be sent until acknowledged





## Other message types
------
### Acknowledgment messages

{  
    &nbsp;&nbsp;&nbsp;&nbsp;type: 'ack'  
    &nbsp;&nbsp;&nbsp;&nbsp;received: // type of message received being acknowledged  
}
- Used to acknowledge a reply request

### Bad messages
{  
    &nbsp;&nbsp;&nbsp;&nbsp;type: 'badMessage'  
    &nbsp;&nbsp;&nbsp;&nbsp;missing: // key in message that was attempted to retrieve, if any  
}
- Used to tell sender that message was in bad format/unreadable

------
Sample mission op (with multirotor)

1. GCS sends each vehicle with a quickscan role a start message.
   The vehicle type is "multirotor-quick"
2. Vehicles will send update messages as they move
3. Any point of interest detected will send a POI message
4. Detailed search vehicles are assigned POIs as they are generated
   The vehicle type is "multirotor-detail"
5. A complete message is received from quick and detailed vehicles when their search is completed
   GCS will reassign quick to detailed by sending start messages with "multirotor-detail"
6. If a detail search vehicle sends a POI message, it is treated as being the target.
   If completed is sent, then the point is assumed to be a false positive, and the vehicle is reassigned.