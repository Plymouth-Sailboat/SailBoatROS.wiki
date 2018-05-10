## What is the sailboat simulator ?

To test controllers without implement them inside a real robot, a simulation of the sailboat has been developed. Controllers message are received by this simulator, which evaluates sailboat behaviour and provide sensors information like GPS, Imu, wind sensor, sail and rudder angle.

## Simulation parameter

Default values of the sailboat parameters are implemented. These ones can be modified using the following command:

* ` -lat` : Latitude
*  `-long` : Longitude
* ` -head` : Heading 
* ` -tw` : true wind orientation 
* ` -atw` : true wind veloctity 
* ` -latrf` : Latitude reference for display
* ` -longrf` : Longitude reference for display
* ` -v` : display information
* ` -vobj` : display GPS coordinate in a define .txt path

Note values of `-head` and `-tw` must be enter in degree. Parameters of the sailboat dynamic can be modified in the script `parameters`.

## Published message

Simulation provides following messages:

* `/GPS` (gps_common::GPSFix) : GPS data of the boat
* `/IMU` (sensor_msgs::Imu) : IMU data of the boat
* `/IMU_Dv` (geometry_msgs::Twist) : Velocity of the boat calculated from the IMU
* `/wind` (geometry_msgs::Pose2D) : Wind direction and speed
* `/rudderAngle` (float) : float containing the actual rudder angle
* `/sailAngle` (float) : float containing the actual sail angle 

All these messages are described [here](https://github.com/Plymouth-Sailboat/SailBoatROS/wiki).

## Simulation plot

Simulate sailboat is display to show sailboat trajectory, sail angle and rudder angle. However, since GPS coordinate can provide very large distance, plot parameters can need to be modified to centre display on your sailboat. Parameters ` -atw` and ` -longrf` define the centre of the display. If modifications need to be made inside the script, see function `plot_sailboat`.