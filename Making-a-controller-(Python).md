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
To build your own controller class, derive from controller.py.
All you have to do is implement the control method and return a geometry_msgs::Twist ROS Message :


# Protected Members
You have access to multiple methods and variables to help you implement your own controller :

These message are automatically received by the controller class at initialization.

# Main Node
Once you have finished coding your controller class, all you need now is to build the node file. This node basically has to create your Controller object et launch it. Here is a template of a node file : 