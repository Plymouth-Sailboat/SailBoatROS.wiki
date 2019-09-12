The Identification node is used to find the model parameters of the boat such as sail lift or inertial moment.

The method uses on-board sensors to fit the model to the real measurements.  
A special trajectory is used to get the most out of the measurements.

Some parameters must first be put in the config file in `sailboat/config/config.txt`. The file `sailboat/config/config_example.txt` shows the description of the parameters. Before the identification process, p6,p7,p8 and p9 must be entered, which are length measurements of the boat. Also an approximate value of p10 which is the inertial moment of the boat must be put.

This method has 3 different nodes : identification, identification_calc and identification_display_comparison. To run them execute :  
```
rosrun sailrobot identification
rosrun sailrobot identification_calc
...
```

The method __identification__ tries to get the maximum velocity of the boat by going on a straight line, and then does a zig-zag to find different parameters involving friction parameters.

Once the data is gathered, by running __identification_calc__, the model is fitted to the real measurements using the NLOpt library (non linear optimizer).

Once the data is found, __identification_display_comparison__ can be launched to see if the simulation model (using the estimated values from __identification_calc__) is fitted to the real values.

![Fitted](https://raw.githubusercontent.com/Plymouth-Sailboat/plymouth-sailboat.github.io/master/img/Wiki/figure_fitted.png)  
This shows the fitted simulation (black line) to the real values (red line).