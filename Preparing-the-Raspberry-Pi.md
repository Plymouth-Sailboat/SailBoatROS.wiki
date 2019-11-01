**This method only applies to the Raspberry Pi 3B. If you have a Raspberry Pi 3B+, follow the instructions in [README](https://github.com/Plymouth-Sailboat/SailBoatROS) or [install the latest image](https://github.com/Plymouth-Sailboat/SailBoatROS/releases/latest) directly.**

---


We are going to prepare the Raspberry Pi to get the packages and the controls running using the [Ubiquity Robotics image](https://downloads.ubiquityrobotics.com/).  
All of the necessary installation information is available on the [README](https://github.com/Plymouth-Sailboat/SailBoatROS) page of this repository. This is a step by step guide to get it installed.

# Prerequisites

- Arduino Mega with [Arduino Code Uploaded](https://github.com/Plymouth-Sailboat/SailBoatArduinoInterface)
- Micro SD card of at least 8Gb
- [Ubiquity Robotics image](https://downloads.ubiquityrobotics.com/)
- A Computer
- Internet via Ethernet cable

# Installation

## Installing the Ubuntu Image from Ubiquity
First you need to put the image from ubiquity to the micro SD card.  
Get the latest image from [Ubiquity Robotics Downloads](https://downloads.ubiquityrobotics.com/).

To upload the image to the SD card you have multiple solutions. You can install [Etcher](https://etcher.io/) which is cross-platform and really easy to use.  
Once Etcher installed and opened, choose the Ubuntu image above, choose the SD card and flash it. It is that simple.

## Connecting to the Raspberry Pi
We suggest using **SSH** to enter the Raspberry Pi. If you feel more comfortable attaching a monitor, a keyboard and a mouse to the Raspberry Pi, it can also be done. We will go through connecting via **SSH**. For people using monitors, skip to [the next step](#cleaning-up-the-image)

To enter your Raspberry Pi via **SSH**, first connect to the wifi spot called ubiquityrobot... . The password is `robotseverywhere`.  

Once connected, **SSH** into it by opening a terminal (for Linux/Mac OS users) or by using [Putty](https://www.putty.org/) (for Windows users).

We will connect to user `Ubuntu` with password `ubuntu`.

### Via a Terminal
Type `ssh ubuntu@10.42.0.1` on the terminal. It will ask for the password, type `ubuntu`. Now you are in !

### Via Putty
After installing [Putty](https://www.putty.org/), type `10.42.0.1` for hostname. Then click open.  
It will ask for username and password next which is `ubuntu` and `ubuntu`.  
![Putty](https://raw.githubusercontent.com/Plymouth-Sailboat/plymouth-sailboat.github.io/master/img/Wiki/putty.PNG)

## Cleaning up the image
This step is optional but will greatly help for your ease of use.

In this step we will first [create a new user](#changing-user) (for added security), [remove all unnecessary processes](#remove-ubuntu-user), [add Swap](add-swap) and finally [change the name of the Raspberry Pi](hostname-and-wifi-hotspot-password).

### Changing user
You should be in the Raspberry Pi using the Ubuntu user if you have followed the previous steps. We will add a new user with your own username and password.

From the terminal in the Raspberry Pi sessions execute : 
```
sudo adduser <username>
```
Change <username> according to the username you want to use. It will then ask for a password that you can choose.

```
sudo usermod -aG sudo <username>
```
Change <username> according to the username you just created. This command will put your user into the sudo group, meaning it will have administrator rights.

Once done, we suggest logging out and changing the user to the one you just created. [Go back](connecting-to-the-raspberry-pi) to the step before with your username and password.

### Remove Ubuntu User
We will now remove all the files in the ubuntu user. This user was created specifically for the Ubiquity Robot, which we don't use.  
You should check that you are using your newly created user to do this step.

Simply execute this command : 
```
sudo userdel ubuntu
```

We have to remove the home folder of this user also by executing : 
```
sudo rm -rf /home/ubuntu
```

### Add Swap
The Raspberry Pi comes with 1Gb of RAM. For our applications, we need a bit more. So we are going to add Swap.  
Swap is RAM memory taken for the hard drive (the SD card in this case). We will add 1Gb of RAM. You could put 2Gb if you want to be more secure. To have 2Gb, replace `1G` by `2G` on the first executed line below.

To do so, execute the lines below : 
```
sudo fallocate -l 1G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

The last line is executed so that the swap is put on everytime we start the Raspberry Pi (otherwise you would have to type the penultimate line at each startup).

### Hostname and Wifi Hotspot Password
This is an optional step. We are going to name our Wifi Hotspot, its password and the name of the Raspberry Pi.

To change the name of the Raspberry Pi (hostname) you have to replace the name `ubiquityrobots` by your hostname in 2 different files : 
```
/etc/hostname
/etc/hosts
```
This will change the Wifi Hotspot name also.

For the Wifi Hotspot password it is a bit hard. You need to change 2 different files again.
```
/usr/lib/python3/dist-packages/pifi/etc_io.py
/etc/pifi/default_ap.em
```
* The first file might not be in python3 but python2.7

Pifi is the python process that launches the hotspot at startup. The old version had a bug where it wouldn't take into account the configuration file `/etc/pifi/default_ap.em`. If you have updated your Ubuntu you might not need to change the first file.

In both file, you would find the configuration of the hotspot resembling this : 
```
...
"802-11-wireless-security": {
    "key-mgmt":...
    "psk": "robotseverywhere"
}
...
```
Replace `robotseverywhere` by your own password.

Not it's time to reboot. By now, you should have a new Wifi hotspot with your hostname and your password. A new user with your own username and password. And a unnecessary process-free Raspberry Pi ready to be put in a robot !

## Updating and Installing Dependencies
For the steps onwards, you will need internet connectivity to the Raspberry Pi. We suggest using an Ethernet connection, but you can also use a wifi connection.

We will install all the dependencies for our boat to work. The Ubiquity Image comes with ROS Kinetic, so it removes a lot of effort to get it running.

We will install the dependencies for our package and our package with them, compile it and run it.

To install the dependencies, run : 
```
sudo apt-get install ros-kinetic-gps-common
sudo apt-get install ros-kinetic-rosserial-arduino
sudo apt-get install ros-kinetic-rosserial
```

Once installed, clone our ROS package and compile it : 
```
git clone https://github.com/Plymouth-Sailboat/SailBoatROS.git
cd SailBoatROS/catkin_ws
catkin_make
source devel/setup.bash
```

Now your Raspberry Pi is ready. To test, attach the Arduino and run : 
```
roslaunch sailrobot start.launch
```

On a new terminal, you should be seeing the arduino's topics by executing `rostopic list` : 
```
/sailboat/GPS
/sailboat/IMU
/sailboat/wind
/sailboat/sailboat_cmd
/sailboat/sailboat_msg
...
```

You could also run one of the controller if you have all the sensors and actuators attached : 
```
rosrun sailrobot potential_field
```