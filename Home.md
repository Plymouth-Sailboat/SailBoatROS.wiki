# Plymouth Sailboat ROS Package
## How does it work ?
Please see the [Arduino Repo wiki](https://github.com/Plymouth-Sailboat/SailBoatArduinoInterface/wiki) to have a better understanding of the low-level and hardware specifications of the sailboat.

The Arduino acts as a gathering interface for all sensors and give their access to the computer which can then apply its control schemes directly to the motors. The Raspberry PI here acts as the main computer on which the high-level control algorithms are launched.

## Control Schemes
To have an idea of the controllers accessible in the Raspberry PI please refer to the [Controls List](/Plymouth-Sailboat/SailBoatROS/wiki/Controllers-List)

## Make your own controller
If you want to make your own controller in a couple of minutes, follow this guide : [Making a Controller (Cpp)](https://github.com/Plymouth-Sailboat/SailBoatROS/wiki/Making-a-controller-(Cpp)) or in Python : [Making a Controller (Python)](https://github.com/Plymouth-Sailboat/SailBoatROS/wiki/Making-a-controller-(Python))