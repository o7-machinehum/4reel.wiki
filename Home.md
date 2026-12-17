# 4reel
Welcome to the 4reel wiki, this will get you up to speed so you can use the hardware. There are two main repositories you should know about.

1. [Hardware Repo](https://github.com/o7-machinehum/4reel)
	- [Schematic](https://github.com/o7-machinehum/4reel/blob/master/rv1103/out/r0.2/4reel_ee.pdf)
2. [OS Repo](https://github.com/o7-machinehum/rkos)
	- This is the OS + application software that runs on the main SoC (RV1103)
	- [Releases](https://github.com/o7-machinehum/rkos/releases)

## Getting Started
Your device ships with an SD card, you simply connect it to your PC via USB. The device will DHCP you an IP address on the *192.168.77.x* subnet. The device itself is at: 192.168.77.1. It is also possible to power over USB and connect with ethernet, however the ethernet port will accept a DHCP address rather than provide one.

## Connect Via Web Portal
- Find the main image web portal at: http://192.168.77.1/
    - This is used to interface with the machine vision components
    - This should be self-documenting, but please open an issue if anything isn't clear.
- Find the firmware update web portal at: http://192.168.77.1:8080/
    - This is used to update the firmware
- Change the root password: http://192.168.77.1:8080/password
    - This is highly recommended

## Connect via C2kit
[C2kit](https://c2kit.ca/) can be used to provision the device and interface with over the cloud. The source code for c2kit lives [here](https://github.com/o7-machinehum/rkos/tree/master/package/c2kit). C2kit is right now **public beta**, since it costs me server wall time, eventually I will have to charge a small (like $3.99) monthly fee for its use.

C2kit is completely optional, it's an *internet bridge* so over the internet you can...
- Update the firmware
- View images
- Control the device with a shell
- More features to come

## Connect via ssh
Of course you can use ssh to connect.

``` bash
ssh root@192.168.77.1 # Password is blank
# Then change your password
```
