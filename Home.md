# Plymouth Sailboat ROS Package
## How does it work ?
Please see the [Arduino Repo wiki](https://github.com/Plymouth-Sailboat/SailBoatArduinoInterface/wiki) to have a better understanding of the low-level and hardware specifications of the sailboat.

The Arduino acts as a gathering interface for all sensors and give their access to the computer which can then apply its control schemes directly to the motors. The Raspberry PI here acts as the main computer on which the high-level control algorithms are launched.

To install all the necessary packages please follow [Preparing the Raspberry Pi](/Plymouth-Sailboat/SailBoatROS/wiki/Preparing-the-Raspberry-Pi).

You can also install directly the linux environment with the image given [here](Plymouth-Sailboat/SailBoatROS/releases/latest), read the [guide](/Plymouth-Sailboat/SailBoatROS/wiki/Install-the-Image) for the installation.

## ROS node
To have a full view of the package go [here](/Plymouth-Sailboat/SailBoatROS/wiki/Sailrobot-Package).
All the data from the Arduino is sent via [rosserial_python](http://wiki.ros.org/rosserial_python) package with `serial_node.py` node. The topics created by the Arduino are : 

Publishers : 
- `/GPS/fix` ([gps_common::GPSFix](http://docs.ros.org/api/gps_common/html/msg/GPSFix.html)) : GPS data of the boat
- `/GPS/NMEA` ([std_msgs::String](http://docs.ros.org/api/std_msgs/html/msg/String.html)) : GPS NMEA string data of the boat
- `/IMU` ([sensor_msgs::Imu](http://docs.ros.org/api/sensor_msgs/html/msg/Imu.html)) : IMU data of the boat
- `/IMU_Dv`([geometry_msgs::Twist](http://docs.ros.org/api/geometry_msgs/html/msg/Twist.html)) : Velocity of the boat
- `/wind` ([geometry_msgs::Pose2D](http://docs.ros.org/api/geometry_msgs/html/msg/Pose2D.html)) : Wind direction and speed
- `/rudderAngle` ([std_msgs::Float32](http://docs.ros.org/api/std_msgs/html/msg/Float32.html)) : Float containing the actual rudder angle
- `/sailAngle` ([std_msgs::Float32](http://docs.ros.org/api/std_msgs/html/msg/Float32.html)) : Float containing the actual sail angle

- `/pc_log` ([std_msgs::String](http://docs.ros.org/api/std_msgs/html/msg/String.html)) : String containing information about what is happening. This is used to log messages inside the controller.

Subscribers : 
- `/sailboat_cmd` ([geometry_msgs::Twist](http://docs.ros.org/api/geometry_msgs/html/msg/Twist.html)) : Topic to send command to
- `/sailboat_msg` ([std_msgs::String](http://docs.ros.org/api/std_msgs/html/msg/String.html)) : Topic to send messages to

When the boat is launched, the rosserial_python node is called from a group called `sailboat`. To subscribe to a published topic you then have to subscribe to `/sailboat/<published_topic>` e.g. `/sailboat/GPS/fix`.

## Control Schemes
To have an idea of the controllers accessible in the Raspberry PI please refer to the [Controls List](/Plymouth-Sailboat/SailBoatROS/wiki/Controllers-List)

## Make your own controller
If you want to make your own controller in a couple of minutes, follow this guide : [Making a Controller (Cpp)](https://github.com/Plymouth-Sailboat/SailBoatROS/wiki/Making-a-controller-(Cpp)) or in Python : [Making a Controller (Python)](https://github.com/Plymouth-Sailboat/SailBoatROS/wiki/Making-a-controller-(Python))