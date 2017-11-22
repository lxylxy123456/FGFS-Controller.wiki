Welcome to the FGFS-Controller wiki!

## Introduction

If you want to play [FGFS](http://www.flightgear.org/) with a [Yoke](http://wiki.flightgear.org/Input_device#Joystick_or_yoke.3F) but do not want to buy one, you can turn your iPhone into a Yoke (even with rudder). 

## Requirement

A Mac book, Xcode (be able to build an app on the device), an iPhone (with acclerometer and teslameter)

## Using the App

Set the "IP address" to the IP address of your computer playing FGFS, set the Port and Frq (for frequency) if necessary. After clicking "Send", the app will send UDP data to your computer. If there is some error, try changing the "IP address" to a domain name (like "github.com") to let the app ask for authorization to use the network. 

Tilt the phone to see changes in Aileron, Elevator, and Rudder. Click on the three buttons to set the current position to 0. Toggle Throttle to set throttle value. 

There are two text boxes at the right at each of Aileron, Elevator, and Rudder. The first box indicates the sensitivity of the measurement. The second box (also the box at the right of "Throttle") indicates the number of copies of data that will be sent out. For example, if the numbers are 1, 2, 3, and 4, the APP will send 10 numbers with UDP, which are Aileron, Elevator, Elevator, Rudder, Rudder, Rudder, Throttle, Throttle, Throttle, Throttle. 

### About the Text

There are several text labels, which shows the raw data and are intended to make debugging easier. Ax, Ay, and Az are raw data from the acclerometer, and Hdg is the raw data from device heading (calculated by the operating system). Aileron, Elevator, Rudder, and Throttle are calculated value by this program, and the exact data are sent to the IP address. 

## Receiving Data

This program sends data which should be processed by FGFS's [Generic Protocol](http://wiki.flightgear.org/Generic_protocol). 

### Editing XML and commands

Download [[FGFSController.xml]] to `/usr/share/flightgear/Protocol/` (for Linux)

Add `--generic=socket,in,12,,6789,udp,FGFSController` to your command when initializing FGFS. 6789 is the default port number. Replace `FGFSController` with your own XML file's name if you are creating your own file, but without the suffix. The file should be placed in `/usr/share/flightgear/Protocol/`. 

You can follow the sample files to edit your own xml files. Note that for some planes, the property to control certain unit is different. For example, 777-200 uses `/controls/engines/engine/throttle` and `/controls/engines/engine[1]/throttle` to control throttle, but c172p uses `/controls/engines/current-engine/throttle`. Refer to [Property Tree](http://wiki.flightgear.org/Property_tree) in FGFS's wiki

Sample command : 

    fgfs --aircraft=c172p --generic=socket,in,12,,6789,udp,FGFSController

See sample project of [[Controlling 777 200|777 200 Instruction]]

### Networking

Then change the IP address in the app (default is `10.100.0.10`) to the IP address of your compuer. Make sure that the phone can send UDP packets to your computer (in the same subnet, no firewall, etc.)

The app sends four float numbers in binary and big-endian format to your computer, which are (aileron, elevator, rudder, and throttle). 

### Debugging

You can change the second parameter of generic command to "out" and add your IP address (i.e. `--generic=socket,out,12,127.0.0.1,6789,udp,FILENAME`) in order to let FGFS write data out. 

You can use two simple Python3 programs to receive and send data. 

Receiving data

	from socket import *
	import struct
	s = socket(AF_INET, SOCK_DGRAM)
	s.bind(('0.0.0.0', 6789))
	a = None
	while 1:
		b = a
		a = s.recv(1000)
		print(struct.unpack('>ffff', a))	# binary
		# print(a)				# plain
		if b != a : print('\a', end='', flush=True)

Sending data

	from socket import *
	import struct
	s = socket(AF_INET, SOCK_DGRAM)
	while 1:
		data = tuple(map(float, input().split()))
		msg = struct.pack('>ffff', *data)	# binary
		# msg = b'%f\t%f\t%f\t%f\n' % data	# plain
		s.sendto(msg, ('127.0.0.1', 6789)) and 0 or None
		print(msg)