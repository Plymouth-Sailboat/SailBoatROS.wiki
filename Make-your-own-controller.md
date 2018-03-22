The Code structured inside the raspberry PI is made as such that adding your own controller is easy.

If you want to make your own controller in a couple of minutes, follow this guide : [Making a Controller (Cpp)](https://github.com/Plymouth-Sailboat/SailBoatROS/wiki/Making-a-controller-(Cpp)) or in Python : [Making a Controller (Python)](https://github.com/Plymouth-Sailboat/SailBoatROS/wiki/Making-a-controller-(Python))

To make your own controller, a virtual class was made to ease your coding and focus on the control method.

# Controller Class
We use OOP to ease your implementation. But for it to work, you need to follow the simple standards given in the guides above. You have to create a controller class, which will contain the control algorithm and it will then be instantiated by the main node.

# Acting upon the boat
The controller class and the control algorithm has to send a message to the boat to act upon its actuators. There are multiple modes as described in the [Arduino wiki](https://github.com/Plymouth-Sailboat/SailBoatArduinoInterface/wiki/Arduino-Mode) that will parse the message given to it and act accordingly.