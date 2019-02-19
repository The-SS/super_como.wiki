The package is organized as follows:

- [setup](#setup)
- [workspace](#workspace)
    - [src](#src)
         - [laser_proc](#laser_proc)
         - [racecar](#racecar)
         - [razor_imu_9dof](#razor_imu_9dof)
         - [rplidar_ros](#rplidar_ros)
         - [urg_c](#urg_c)
         - [urg_node](#urg_node)
         - [vesc](#vesc)
         - [zed-ros-wrapper](#zed-ros-wrapper)
- [build.sh](#buildsh)

## setup
Contains scripts to set up a Jetson TX2.
## workspace
The root of ROS workspace. This is where `catkin_make` is invoked.

### src
`src` folder that contains all the packages required to operate the car.
    
* #### laser_proc
    This package converts `sensor_msgs/LaserScan` to `sensor_msgs/MultiEchoLaserScan`. The package is a submodule of [ros-perception/laser_proc](https://github.com/ros-perception/laser_proc).

* #### racecar
    This package contains the low-level drivers that start up the Hokuyo Lidar, the IMU, and the electronic speed controller (VESC) packages. This package was developed by MIT and provides the necessary tools to control the steering and throttle of the car. In our package, it is provided as a submodule of [mit-racecar/racecar](https://github.com/mit-racecar/racecar).
 
* #### razor_imu_9dof
    This contains the ROS driver to use the Razor 9DoF IMU. This package is a submodule of [KristofRobot/razor_imu_9dof](https://github.com/KristofRobot/razor_imu_9dof).

* #### rplidar_ros
    This contains the ROS package to operate the RPLidar (A2 and A3 versions). This package is a submodule of [Slamtec/rplidar_ros](https://github.com/Slamtec/rplidar_ros).

* #### urg_c
    This is a project with sample programs of the URG library. It is required to operate the Hokuyo Lidar. The package is a submodule of [ros-drivers/urg_c](https://github.com/ros-drivers/urg_c).

* #### urg_node
    This is a ROS wrapper for the [`urg_c`](#urg_c) library. It is also required to operate the Hokuyo Lidar. The package is a submodule of [ros-drivers/urg_node](https://github.com/ros-drivers/urg_node).

* #### vesc
    This package contains drivers, ROS messages, and meta-packages required by the [racecar](#racecar) package to operate the VESC. This package was developed by MIT and is used here as a submodule of [mit-racecar/vesc](https://github.com/mit-racecar/vesc).

* #### zed-ros-wrapper
    This package provides a ROS wrapper for the ZED SDK. It is a submodule of [stereolabs/zed-ros-wrapper](https://github.com/stereolabs/zed-ros-wrapper).

## build.sh
This script provides an all-in-one tool to fetch the required submodules, build the workspace (for the first time), and rebuild it when the user desires. To build/re-build the workspace, it invokes `catkin_make` at the root of the ROS workspace.