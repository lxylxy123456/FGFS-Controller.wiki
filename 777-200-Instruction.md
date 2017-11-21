Follow the following steps to control 777-200 with FGFS Controller

0. Install 777-200 if you do not have it in the default list (`fgfs --show-aircrafts`)

1. Copy [[ctl777.xml]] to `/usr/share/flightgear/Protocol/ctl777.xml` (for linux)

2. Run the following code to initialize FGFS

	fgfs --aircraft=777-200 --generic=socket,in,12,,6788,udp,ctl777

3. Run the following Python3 script to make a copy of throttle data

	from socket import *
	import struct
	s = socket(AF_INET, SOCK_DGRAM)
	s.bind(('0.0.0.0', 6789))
	while 1 :
		data = s.recv(1000)
		a, e, r, t = struct.unpack('>ffff', data)
		msg = struct.pack('>fffff', a, e, r, t, t)
		s.sendto(msg, ('127.0.0.1', 6788)) and 0 or None
		print(msg)

4. Send data from your mobile phone