The system is setup to run using multiple process. This adds flexibility and modularity compared to a monolithic code base. An overview of the different processes is shown below: 

[[https://github.com/walchko/soccer2/blob/master/pics/Robot_Processes.png|alt=Robot]]

This architecture allows processes to be run or stopped without the entire system going down. This also adds a degree of robustness, since a process that crashes doesn't kill the entire system.

## Processes

* Hardware - controls motors, leds, servos, etc
* Camera - publishes images from USB camera, streams base64 encoded images
* Video Odemetry - processes images and estimates odometry
* Audio - handles voice interactions and sound effects
* Joystick - allows the user to send commands via a PS4 controller
* Keyboard
* Navigation
* Control
* Map