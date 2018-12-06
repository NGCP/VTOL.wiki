Radio communication can be simulated without the use of XBee radios. 

Under "comm_simulation" in the configs file, when "toggled_on" is set to true, a comm_simulation thread is started that will read commands from the specified text file(under "comm_sim_file") and send them to xbee_callback. Messages sent to xbee_callback are formatted as if they were sent by radio from GCS, as JSON strings.

## comm_sim.txt formatting:
Commands from the text file are read line by line. Each line should include the time to execute the instruction and the message formatted as a JSON string. "~" is used as a delimiter. For example:

```
0.0~{"type":"start", "searchArea":{"center":[1, 1], "rad1":0, "rad2":100}}
1.0~{"type":"pause"}
2.0~{"type":"resume"}
3.0~{"type":"stop"}
```
More info about proper message formatting can be found on the [JSON Message Formatting](https://github.com/NGCP/VTOL/wiki/GCS-JSON-Message-Formatting) wiki page.