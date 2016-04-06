There are various processes running and these processes talk to each other through multiple interfaces.

[[https://github.com/walchko/soccer2/blob/master/pics/Robot.png|alt=Robot]]

A list of the interfaces is below:

| Header | Format                                 |
|--------|----------------------------------------|
|header  | {time_stamp}                           |
|vec     | {x,y,z}                                |
|twist   | {linear[vec],angular[vec]}             |
|wrench  | {force[vec],torque[vec]}               |
|cmd     | {motors:[1,2,3,4],servo[1,2], ...}     |
|sound   | {sound}                                |
|imu     | {accel[vec],gyro[vec],comp[vec],temp}  |
|sensor  | {header,[imu], ...}                    |
|image   | {header,image}                         |
|pose    | {x,y,heading}                          |

These are all passed as Python Dictionaries.
