We are going to prepare the Raspberry Pi to get the packages and the controls running using the [Ubiquity Robotics image](https://downloads.ubiquityrobotics.com/).  
All of the necessary installation information is available on the [README](https://github.com/Plymouth-Sailboat/SailBoatROS) page of this repository. This is a step by step guide to get it installed.

## Prerequisites

- Arduino Mega with [Arduino Code Uploaded](https://github.com/Plymouth-Sailboat/SailBoatArduinoInterface)
- Micro SD card of at least 8Gb
- [Ubiquity Robotics image](https://downloads.ubiquityrobotics.com/)
- A Computer
- Internet via Ethernet cable

## Installation

### Installing the Ubuntu Image from Ubiquity
First you need to put the image from ubiquity to the micro SD card.  
Get the latest image from [Ubiquity Robotics Downloads](https://downloads.ubiquityrobotics.com/).

To upload the image to the SD card you have multiple solutions. You can install [Etcher](https://etcher.io/) which is cross-platform and really easy to use.  
Once Etcher installed and opened, choose the Ubuntu image above, choose the SD card and flash it. It is that simple.

### Connecting to the Raspberry Pi
We suggest using **SSH** to enter the Raspberry Pi. If you feel more comfortable attaching a monitor, a keyboard and a mouse to the Raspberry Pi, it can also be done. We will go through connecting via **SSH**. For people using monitors, skip to [the next step](#cleaning-up-the-image)

To enter your Raspberry Pi via **SSH**, first connect to the wifi spot called ubiquityrobot... . The password is `robotseverywhere`.  

Once connected, **SSH** into it by opening a terminal (for Linux/Mac OS users) or by using [Putty](https://www.putty.org/) (for Windows users).

We will connect to user `Ubuntu` with password `ubuntu`.

#### Via a Terminal
Type `ssh ubuntu@10.42.0.1` on the terminal. It will ask for the password, type `ubuntu`. Now you are in !

#### Via Putty
After installing [Putty](https://www.putty.org/), type `10.42.0.1` for hostname. Then click open.  
It will ask for username and password next which is `ubuntu` and `ubuntu`.  
![Putty](https://raw.githubusercontent.com/Plymouth-Sailboat/plymouth-sailboat.github.io/master/img/Wiki/putty.PNG)

### Cleaning up the image
This step is optional but will greatly help for your ease of use.

In this step we will first [create a new user](#changing-user) (for added security), [remove all unnecessary processes](#remove-ubuntu-user), [add Swap](add-swap) and finally [change the name of the Raspberry Pi](hostname-and-wifi-hotspot-password).

#### Changing user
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

#### Remove Ubuntu User
We will now remove all the files in the ubuntu user. This user was created specifically for the Ubiquity Robot, which we don't use.

#### Add Swap

#### Hostname and Wifi Hotspot Password

### Updating and Installing Dependencies
For the steps onwards, you will need internet connectivity to the Raspberry Pi. We suggest using an Ethernet connection, but you can also use a wifi connection.

We will install all the dependencies for our boat to work. The Ubiquity Image comes with