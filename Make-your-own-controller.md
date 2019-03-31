The Code structured inside the raspberry PI is made as such that adding your own controller is easy.

If you want to make your own controller in a couple of minutes, follow this guide : [Making a Controller (Cpp)](https://github.com/Plymouth-Sailboat/SailBoatROS/wiki/Making-a-controller-(Cpp)) or in Python : [Making a Controller (Python)](https://github.com/Plymouth-Sailboat/SailBoatROS/wiki/Making-a-controller-(Python))

To make your own controller, a virtual class was made to ease your coding and focus on the control method.

# Controller Class
We use OOP to ease your implementation. But for it to work, you need to follow the simple standards given in the guides above. You have to create a controller class, which will contain the control algorithm and it will then be instantiated by the main node.

# Utilities Class
We have added an utility class to help writing controllers. This class has to be imported in your controller if you want to use it : (Python) `import utilities`, (C++) `#include <utilities.hpp>`
This class includes simple functions to calculate GPS distances between two GPS points, GPS bearing or tranform a Quaternion to euler angles : 
* `GPSDist(latitude_1, longitude_1, latitude_2, longitude_2)` : calculates the distance between two GPS points
* `GPSDistFast(latitude_1, longitude_1, latitude_2, longitude_2)` : same as above but faster and less accurate
* `GPSBearing(latitude_1, longitude_1, latitude_2, longitude_2)` : calculates the departure bearing between two GPS points
* `GPSToCartesian(latitude, longitude)` : transforms GPS data in cartesian XYZ on earth surface
* `QuaternionToEuler(w, x, y, z)` : transforms Quaternion to Euler angles

Other functions are standard control functions : 
* `TackingStrategy(...)` : returns a heading depending on the wind and actual boat heading
* `StandardCommand(currentHeading, heading, wind)` : returns a rudder and sail optimal command

To call those functions : 
* (Python) once imported you can use the function directly `utilities.GPSDist(...)`
* (C++) the functions are static so use as `Utility::GPSDist(...)`.

**Don't hesitate to look at the code directly** : [Python](https://github.com/Plymouth-Sailboat/SailBoatROS/blob/master/sailrobot/scripts/utilities.py)/[Hpp](https://github.com/Plymouth-Sailboat/SailBoatROS/blob/master/sailrobot/include/utilities.hpp)/[Cpp](https://github.com/Plymouth-Sailboat/SailBoatROS/blob/master/sailrobot/src/utilities.cpp)

# Acting upon the boat
The controller class and the control algorithm have to send a message to the boat to act upon its actuators. There are multiple modes as described in the [Arduino wiki](https://github.com/Plymouth-Sailboat/SailBoatArduinoInterface/wiki/Arduino-Mode) that will parse the message given to it and act accordingly.