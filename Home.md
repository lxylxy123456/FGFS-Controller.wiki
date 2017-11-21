# Welcome

Welcome to the FGFS-Controller wiki!

## Introduction

If you want to play [FGFS](http://www.flightgear.org/) with a [Yoke](http://wiki.flightgear.org/Input_device#Joystick_or_yoke.3F) but do not want to buy one, you can turn your iPhone into a Yoke (even with rudder). 

## Requirement

A Mac book, Xcode (be able to build an app on the device), an iPhone (with acclerometer and teslameter)

## Using App

Set the "IP address" to the IP address of your computer playing FGFS, set the Port and Frq (for frequency) if necessary. After clicking "Send", the app will send UDP data to your computer. If there is some error, try changing the "IP address" to a domain name (like "github.com") to let the app ask for authorization to use the network. 

Tilt the phone to see changes in Aileron, Elevator, and Rudder. Click on the three buttons to set the current position to 0. Toggle Throttle to set throttle value. 

## Receiving Data

This program sends data which should be processed by FGFS's [Generic Protocol](http://wiki.flightgear.org/Generic_protocol). 

### Editing XML and commands

Add `--generic=socket,in,12,,6789,udp,FILENAME` to your command when initializing FGFS. Replace `FILENAME` with your XML file, but without the suffix. The file should be placed in `/usr/share/flightgear/Protocol/`. 

You can follow the sample files to edit your own xml files. Note that for some planes, the property to control certain unit is different. For example, 777-200 uses `/controls/engines/engine/throttle` to control throttle, but c172p uses `/controls/engines/current-engine/throttle`. Refer to [Property Tree](http://wiki.flightgear.org/Property_tree) in FGFS's wiki

For sample files, see [[ctl777.xml]] and [[ctlc172p.xml]]. 

Sample commands: 

    fgfs --aircraft=777-200 --generic=socket,in,12,,6789,udp,ctl777
    fgfs --aircraft=c172p --generic=socket,in,12,,6789,udp,ctlc172p

### Networking

Then change the IP address in the app (default is `10.100.0.10`) to the IP address of your compuer. Make sure that the phone can send UDP packets to your computer (in the same subnet, no firewall, etc.)

The app sends four float numbers in binary and big-endian format to your computer, which are (aileron, elevator, rudder, and throttle). 
