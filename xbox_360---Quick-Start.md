A ROS interface to the RoadNarrows HIDXbox360 library functions.

See the [peripherals installation guide](https://github.com/roadnarrows-robotics/peripherals/wiki/installation)

`rosrun hid xbox_360`

### Published
* /xbox_360/controller_360_state (message type: hid/Controller360State)

### Subscribed 
* /xbox_360/rumble_command (message type: hid/RumbleCmd)

### Services
* /xbox_360/ping
* /xbox_360/set_rumble
* /xbox_360/set_led
