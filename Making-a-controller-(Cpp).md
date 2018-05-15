# Structure of the node
To make your own controller please follow the convention :
```
- sailrobot
    - src
        - (node name)
            - (node main file)
            - (controller cpp)
    - include
        - (node name)
            - (controller hpp)
```

# Controller Class
To build your own controller class, derive from controller.hpp.
Make sure to initialize the base class with the controller name, the loop rate and the [Arduino Mode](https://github.com/Plymouth-Sailboat/SailBoatArduinoInterface/wiki/Arduino-Mode).
Here is a template of a controller with the bare minimum requirements :  


\<MyController>.hpp
```cpp
#ifndef <MYCONTROLLER>_HPP
#define <MYCONTROLLER>_HPP

#include "controller.hpp" //Includes the Controller class which initialize automatically all the communication with the arduino

namespace Sailboat{
    class <MyController> : public Controller{
            <MyController>(std::string name, int looprate) 
                : Controller(name,looprate, <CONTROLLER::MODE>){}
        
            public:
		    void setup(ros::NodeHandle* n);
		    geometry_msgs::Twist control();

            ...
    };
}
#endif
```

\<MyController>.cpp
```cpp
#include "<MyControllerNodeFolder>/<MyController>.hpp"

void <MyController>::setup(ros::NodeHandle* n){
    ...
}

geometry_msgs::Twist <MyController>::control(){
    ...

    return TwistMessage;
}
```
Edit `<CONTROLLER::MODE>` depending on the [Arduino Mode](https://github.com/Plymouth-Sailboat/SailBoatArduinoInterface/wiki/Arduino-Mode) you want to use.

All you have to do is implement the control method and the setup method : 
```cpp
void setup(ros::NodeHandle* n);
geometry_msgs::Twist control();
```
* The setup method is the method called at the start of the node. You can add subscribers, publishers or just initialize your variables.
* The control method should return a [geometry_msgs::Twist](http://docs.ros.org/api/geometry_msgs/html/msg/Twist.html) ROS Message according to the [Arduino Mode](https://github.com/Plymouth-Sailboat/SailBoatArduinoInterface/wiki/Arduino-Mode).

Don't be afraid to Copy/Paste these codes. Just be careful to change all the names accordingly (everything in brackets).

# Protected Members
You have access to multiple methods and variables to help you implement your own controller :

* `gpsMsg` ([gps_common::GPSFix](http://docs.ros.org/hydro/api/gps_common/html/msg/GPSFix.html)) : message containing GPS information of the boat
* `imuMsg` ([sensor_msgs::Imu](http://docs.ros.org/api/sensor_msgs/html/msg/Imu.html)) : message containing IMU information of the boat
* `windMsg` ([geometry_msgs::Pose2D](http://docs.ros.org/api/geometry_msgs/html/msg/Pose2D.html)) : message containing Wind Sensor information of the boat
* `velMsg` ([geometry_msgs::Twist](http://docs.ros.org/api/geometry_msgs/html/msg/Twist.html)) : message containing velocity of the boat from the IMU
* `rudderAngle` (float) : float containing the actual rudder angle
* `sailAngle` (float) : float containing the actual sail angle
* `n` (ros::NodeHandle) : In case you want to subscribe to other topics

In case the boat has a 2nd rudder, it can be accessed by : 
* `rudder2Angle` (float) : float containing the actual 2nd rudder angle

These message are automatically received by the controller class at initialization.

# Main Node
Once you have finished coding your controller class, all you need now is to build the node file. This node basically creates your Controller object and loops through the control algorithm by calling the function `loop()`. Here is a template of a node file : 
```cpp
#include "<node name>/<controller hpp>"

int main(int argc, char **argv)
{
    <Controller Name> controller("Controller", 10);
    controller.init(argc, argv);

    while (ros::ok())
    {
	controller.loop();
    }
    
    return 0;
}
```
Replace the names in the angle brackets accordingly.