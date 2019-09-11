# Package Summary
The sailrobot package provides groups of algorithms for sailboat control.

* Maintainer status: maintained
* Maintainer: Vautier U.
* Author: Ulysse Vautier <ulysse.vautier AT plymouth DOT ac DOT uk>
* License: GPL v3
* Source: git https://github.com/Plymouth-Sailboat/SailBoatROS (branch: master)

# Algorithms

# 0 Nodes

## 0.0 [potential_field](/Plymouth-Sailboat/SailBoatROS/wiki/Potential-Field)

The Potential Field is a well known navigation algorithm using a vector field with attractive points (goal points) and repulsive points (obstacles). In this version, the wind is taken into account for the sailboat.

#### 0.0.0 Used Subscribed Topics

/GPS/fix ([common_msgs/GPSFix](http://docs.ros.org/hydro/api/gps_common/html/msg/GPSFix.html))
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Current GPS Coordinates of the sailboat.

/IMU ([sensor_msgs/IMU](http://docs.ros.org/kinetic/api/sensor_msgs/html/msg/Imu.html))  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Current heading of the sailboat.

/wind ([geometry_msgs/Pose2D](http://docs.ros.org/api/geometry_msgs/html/msg/Pose2D.html))  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Force and Direction of wind.

#### 0.0.1 Published Topics

/sailboat_cmd ([geometry_msgs/Twist](http://docs.ros.org/api/geometry_msgs/html/msg/Twist.html))  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Heading Vector of the calculated potential.

#### 0.0.2 Parameters

~goal (string, default: data/goalpoint.txt)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Filepath (absolute or relative) of the GPS coordinates file for the goal waypoints.

~obstacles (string, default: data/obstacles.txt)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Filepath (absolute or relative) of the GPS coordinates file for the obstacle waypoints.

## 0.1 [waypoint_follower](/Plymouth-Sailboat/SailBoatROS/wiki/Waypoint-Follower)
The Waypoint Follower is a simple algorithm that controls the sailboat to go from one waypoint to the other.

#### 0.1.0 Used Subscribed Topics

/GPS/fix ([common_msgs/GPSFix](http://docs.ros.org/hydro/api/gps_common/html/msg/GPSFix.html))
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Current GPS Coordinates of the sailboat.

/IMU ([sensor_msgs/IMU](http://docs.ros.org/kinetic/api/sensor_msgs/html/msg/Imu.html))  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Current heading of the sailboat.

/wind ([geometry_msgs/Pose2D](http://docs.ros.org/api/geometry_msgs/html/msg/Pose2D.html))  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Force and Direction of wind.

#### 0.1.1 Published Topics

/sailboat_cmd ([geometry_msgs/Twist](http://docs.ros.org/api/geometry_msgs/html/msg/Twist.html))  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Heading angle of the bearing between the sailboat and the next waypoint.

#### 0.1.2 Parameters

~waypoints (string, default: data/waypoints.txt)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Filepath (absolute or relative) of the GPS coordinates file for the waypoints.

## 0.2 [line_following](/Plymouth-Sailboat/SailBoatROS/wiki/Line-Follower)
The Line Following algorithm can be seen as a Waypoint Follower. The difference is that the sailboat will try to stay as close as possible of the line between one waypoint to the next.

#### 0.2.0 Used Subscribed Topics

/GPS/fix ([common_msgs/GPSFix](http://docs.ros.org/hydro/api/gps_common/html/msg/GPSFix.html))
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Current GPS Coordinates of the sailboat.

/IMU ([sensor_msgs/IMU](http://docs.ros.org/kinetic/api/sensor_msgs/html/msg/Imu.html))  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Current heading of the sailboat.

/wind ([geometry_msgs/Pose2D](http://docs.ros.org/api/geometry_msgs/html/msg/Pose2D.html))  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Force and Direction of wind.

#### 0.2.1 Published Topics

/sailboat_cmd ([geometry_msgs/Twist](http://docs.ros.org/api/geometry_msgs/html/msg/Twist.html))  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Rudder and Sail angle.

#### 0.2.2 Parameters

~waypoints (string, default: data/line_following.txt)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Filepath (absolute or relative) of the GPS coordinates file for the waypoints.

## 0.3 [target_reach](/Plymouth-Sailboat/SailBoatROS/wiki/Position-Keeping)
The keeping position algorithm is hard. The sailboat has to stay in position centered on a GPS coordinate. This algorithm does a complex scenario to position itself upwind when arriving on the waypoint and tries to stay on it.

#### 0.3.0 Used Subscribed Topics

/GPS/fix ([common_msgs/GPSFix](http://docs.ros.org/hydro/api/gps_common/html/msg/GPSFix.html))
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Current GPS Coordinates of the sailboat.

/IMU ([sensor_msgs/IMU](http://docs.ros.org/kinetic/api/sensor_msgs/html/msg/Imu.html))  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Current heading of the sailboat.

/wind ([geometry_msgs/Pose2D](http://docs.ros.org/api/geometry_msgs/html/msg/Pose2D.html))  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Force and Direction of wind.

#### 0.3.1 Published Topics

/sailboat_cmd ([geometry_msgs/Twist](http://docs.ros.org/api/geometry_msgs/html/msg/Twist.html))  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Rudder and Sail angle.