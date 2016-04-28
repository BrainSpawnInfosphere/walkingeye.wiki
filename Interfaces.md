There are various processes running and these processes talk to each other through multiple interfaces.

[[https://github.com/walchko/soccer2/blob/master/pics/Robot_Processes.png|alt=Robot]]

My system draws from messages defined by [ROS](www.ros.org). A list of the interfaces is below:

| Header | Format                                 |
|--------|----------------------------------------|
|header     | {sequence_id[int], time_stamp[int]{secs,nsec}}      |
|point      | {x,y,z}                                             |
|vec        | {x,y,z}                                             |
|quaternion | {x,y,z,w}                                           |
|twist      | {linear[vec],angular[vec]}                          |
|wrench     | {force[vec],torque[vec]}                            |
|imu        | {header, accel[vec],gyro[vec],comp[vec],temp}       |
|range      | {header, fov[float], limits[float]{min,max}, range} |
|image      | {header, image}                                     |
|pose       | {position[point], orientation[quaternion]}  |
|poseStamped| {header, position[point], orientation[quaternion]}  |
|odom       | {header, frame[string], pose(position), twist(velocity)}  |
|text       | {header, message[string]}                           |
|path       | {header, poses[poseStamped]}                           |
|getPlan    | {start[poseStamped], stop[poseStamped]}                           |

These are all passed as Python Dictionaries.
