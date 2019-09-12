Two nodes are used for the simulation. They are both independent and can be used separately.

Two nodes are used for the simulation : __simuBoat__ and __displayBoat__. To launch the whole simulation in one command, execute :  
```
roslaunch sailrobot simuBoat.launch
```

This will launch rviz and the simulation of the boat :  
![Simulation](https://raw.githubusercontent.com/Plymouth-Sailboat/plymouth-sailboat.github.io/master/img/Wiki/simulation_snap.png)

The __simuBoat__ node simply simulates GPS, IMU and wind sensor data.  
The __displayBoat__ node takes all the data from sailboats and publishes display data for rviz.

When the simulation is launched, any other nodes can be launched to visualize the behavior of the boat.