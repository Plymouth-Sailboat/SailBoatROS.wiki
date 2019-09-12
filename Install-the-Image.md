An SD Card image is available [here](https://github.com/Plymouth-Sailboat/SailBoatROS/releases/latest) containing a complete environment for the sailboat. You will need a minimum of 8Gb SD card and you can use [Etcher](https://etcher.io/) to write the image directly to your SD Card.

# Writing to Card

First download the Ubuntu Image `sailboat-clone.img.xz` which is a compressed image. You can then plug your SD card and launch Etcher to upload the image to the Card.

Your card is now ready !

The user inside this OS is :  
username : sailboat  
password : sailboat  

~~The Wifi Hotspot that is launched at start is :~~  
~~SSID : plymouth-sailboat1...~~  
~~password : sailboat~~

**Note :** The wifi hotspot doesn't work anymore on the new image with the Raspberry Pi 3B+. The raspberry pi has to be connected using a monitored to add a Wifi connection before accessing using ssh.  

## Expand filesystem

If your card is more than 8Gb you have to expand the card to be able to use the remaining space.
To do so, go into the Raspberry Pi and execute the following commands : 
```
sudo raspi-config --expand--rootfs
sudo reboot
```