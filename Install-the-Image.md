An SD Card image is available [here](https://github.com/Plymouth-Sailboat/SailBoatROS/releases/latest) containing a complete environment for the sailboat. You will need a minimum of 16Gb SD card and you can use [Etcher](https://etcher.io/) to write the image directly to your SD Card.

# Writing to Card

First download the [latest release](https://github.com/Plymouth-Sailboat/SailBoatROS/releases/latest) of the Ubuntu Mate Image `sailboat_....img.xz` which is a compressed image. You can then plug your SD card and launch Etcher to upload the image to the Card.

Your card is now ready !

The user inside this OS is :  
username : sailboat  
password : sailboat  

The Wifi Hotspot that is launched at start is :  
  * SSID : sailboat...  
  * password : sailboat

The Wifi Hotspot serves as an access point when no internet is available. The first time, if you don't have a monitor, a keyboard and a mouse next to you, you can **SSH** directly to the Raspberry Pi.  

To do so, here are the procedure, whether you are on Linux/MacOS (Via a Terminal) or Windows (Via Putty).  
First connect to the hotspot wifi, then follow the instructions below.

### Via a Terminal
Type `ssh sailboat@sailboat.local` on the terminal. It will ask for the password, type `sailboat`. Now you are in !

### Via Putty
After installing [Putty](https://www.putty.org/), type `10.42.0.1` or `sailboat.local` for hostname. Then click open.  
It will ask for username and password next which is `sailboat` and `sailboat`.  
![Putty](https://raw.githubusercontent.com/Plymouth-Sailboat/plymouth-sailboat.github.io/master/img/Wiki/putty.PNG)

## Expand filesystem

The image was shrunk to use the least memory possible. You have to expand the card to be able to use the remaining space.
To do so, go into the Raspberry Pi and execute the following commands : 
```
sudo raspi-config --expand--rootfs
sudo reboot
```

## Be up-to-date

The image might be behind and might miss some essential fixes. Make sure to update the package.

Update everything to be up-to-date :  
```
cd ~/ros_catkin/src
git pull
cd ../
catkin_make
```