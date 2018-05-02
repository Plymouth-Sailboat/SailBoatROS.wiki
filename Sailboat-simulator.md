## What is the sailboat simulator ?

To test your own controller without implement it inside a real robot, a simulation of the sailboat has been developed. This simulator sends messages which should come from Arduino, like GPS, Imu, wind sensor, sail and rudder angle. Messages broadcast by controls are received by simulator, which evaluates the behaviour of the sailboat and provide sensors information for controllers.

## Simulation parameter

Default values of the sailboat parameters are implemented. These ones can be modified using the following command:

* ` -lat` : Latitude
*  `-long` : Longitude
* ` -head` : Heading 
* ` -tw` : true wind orientation 
* ` -atw` : true wind veloctity 
* ` -latrf` : Latitude reference
* ` -longrf` : Longitude reference
* ` -v` : display information

Note value of `-head` and `-tw` must be enter in degree. Parameters of the sailboat dynamic can be modified in the script `parameters`.

## Published message

The simulation provides the following message:

* `/GPS` (gps_common::GPSFix) : GPS data of the boat
* `/IMU` (sensor_msgs::Imu) : IMU data of the boat
* `/IMU_Dv` (geometry_msgs::Twist) : Velocity of the boat calculated from the IMU
* `/wind` (geometry_msgs::Pose2D) : Wind direction and speed
* `/rudderAngle` (float) : float containing the actual rudder angle
* `/sailAngle` (float) : float containing the actual sail angle 

All these messages are described [here](https://github.com/Plymouth-Sailboat/SailBoatROS/wiki).

## Simulation plot

A simulate sailboat is display to show sailboat trajectory, sail angle and rudder angle. However, since GPS coordinate can provide very large distance, plot parameters can need to be modified to centre display on your sailboat. Parameters ` -atw` and ` -longrf` define the centre of the display. If modifications need to be made inside the script, see function `plot_sailboat`.