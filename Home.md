CMakeList - ros system file. regulates attached packages\
[config](https://github.com/photone3335/Phone_speed/wiki/config.yaml) - config file for phone app. Each variable explained inside.\
package - ros system file. Contains information about creator and version of build. Not used\
speed.launch - Starts this node, and node to receive information from phone. Also, configuring last one with config file.\
speed2.launch  - Starts the node and attached package. Config is estimated inside launch file.\
[speed.cpp](https://github.com/photone3335/Phone_speed/wiki/speed.cpp) - main executable.\
\
\
Used packages:\
\
[robot_pose_ekf](https://github.com/ros-planning/robot_pose_ekf) - package, allowing to estimate robot position based on multiple sensors. This package used to get accelerations and gravity vector.\
[gps_umd](https://github.com/swri-robotics/gps_umd) - package, used to estimate gravity vector from given data.\

