## Installing OpenSolo on 3DR Solo

## Running python scripts on 3DR Solo
WIFI: SoloLink_NGCP
Password: ngcpsolo
## Getting images from GoPro in OpenCV
Currently implemented in init_camera() and take_picture() [here](https://github.com/NGCP/VTOL/blob/master/cv.py#L28)
On windows, this command must be run prior to running the program:
`setx OPENCV_FFMPEG_CAPTURE_OPTIONS "protocol_whitelist;file,rtp,udp" /M`

## Connecting 3DR Solo to QGroundControl