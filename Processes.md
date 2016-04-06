The system is setup to run using multiple process. This adds flexibility and modularity compared to a monolithic code base. An overview of the different processes is shown below: 

[[https://github.com/walchko/soccer2/blob/master/pics/Robot.png|alt=Robot]]

This architecture allows processes to be run or stopped without the entire system going down. This also adds a degree of robustness, since a process that crashes doesn't kill the entire system.

## Processes

* RobotHardwareServer - controls motors, leds, servos, etc
* RobotCameraServer - publishes images from USB camera, streams base64 encoded images
* RobotAudioServer - handles voice interactions and sound effects
* js - allows the user to send commands via a PS4 controller