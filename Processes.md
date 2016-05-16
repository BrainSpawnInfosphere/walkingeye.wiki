The system is setup to run using multiple process. This adds flexibility and modularity compared to a monolithic code base. An overview of the different processes is shown below: 

[[https://github.com/walchko/soccer2/blob/master/pics/Robot_Processes.png|alt=Robot]]

The above diagram shows the current processes done or under development. They are connected by a messaging system: 

* **P**: publisher
* **S**: subscriber
* **I**: a simple TCP/IP interface usually to the internet
* **V**: service

This architecture allows processes to be run or stopped without the entire system going down. This also adds a degree of robustness, since a process that crashes doesn't kill the entire system.

## Processes

* **Hardware** - controls motors, leds, servos, etc
* **Video** - was Camera, publishes images from USB camera, streams base64 encoded images
* **Video Odemetry** - processes images and estimates odometry
* **Audio** - handles voice interactions and sound effects
* **Joystick** - allows the user to send commands via a PS4 controller
* **Keyboard** - allows the user to send motion commands via keybord or type messages (bypassing microphone->speech->text conversion) to test audio plugins
* **Navigation** - uses optimal filtering to perform sensor fusion (imu, video, etc) and determine distance travelled
* **Control** - takes motion commands and calculates motor values
* **Map** - given desired start/stop/time, this will perform path planning