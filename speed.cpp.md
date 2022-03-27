* poseCallback - outputs current position in console. For testing purposes\
\
* imuRedirect - extracts acceleration and gravitation vetorfrom received data. Calculates velovitu based on readings\
receives data from phone accelerator through assigned node.\
more in-depth explanation for quaterions rotation used in function can be found [here](https://en.wikipedia.org/wiki/Quaternions_and_spatial_rotation).\
\
* main - sets up a node. Subscribes to node translating filtered data from phone. Estimate time span between data readings and calculate velocity\
\
\
This program uses message type "sensor_msgs/Imu". Description of this message can be found [here](http://docs.ros.org/en/lunar/api/sensor_msgs/html/msg/Imu.html)

