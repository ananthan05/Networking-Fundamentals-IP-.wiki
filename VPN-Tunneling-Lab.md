# Lab environment >  This lab has been tested on pre-built Ubuntu 16.04 VM 

> 2 Task 1: Network Setup
We need at least three VMs:

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/2c39a4ca-e5fb-4ec7-a4ff-89e02962db5f)

> Testing
* VPN client can communicate with VPN Server

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/cd943202-2dac-4813-b418-0a33267764e3)

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/7c97c684-8651-4f4c-8d71-2252bbd8c3f9)

* VPN Server can communicate with Host V

VPN Server and Host V must be statically configured

Host V

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/d0b9370a-85f2-47e9-bd88-afee4058dc5d)

VPN Server

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/811145e2-ef3e-4ce9-869e-9704579a5e96)

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/a144ee93-9cf0-4202-948a-3d19f8d90f68)

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/efaf0eeb-6c68-40c8-9929-9bec664f7b94)

* Host U should not be able to communicate with Host V

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/3ebea093-2551-483f-b507-baf5e897fea5)

> Task 2: Create and Configure TUN Interface

3.1 Task 2.a: Name of the Interface

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/36cc408d-2ab0-49df-b352-fa0996e02805)

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/255785d5-3a8f-431e-8c94-fe8f3b74a73d)

After changing tun as the prefix of the interface as my name

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/96c63744-6f1a-4fcd-90e7-d31648db0f4c)

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/ea9abe26-9c8f-4e37-99c6-1c71243b0759)

3.2 Task 2.b: Set up the TUN Interface

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/29deb70e-87c3-44f0-b5ba-d27b3118f494)

After running the two commands,run the "ip address" command again  we can notice that ip address are assigned 

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/cb35fc74-9768-4545-8692-fff77c389ae7)

Task 2.c: Read from the TUN Interface

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/9edf97b9-45ba-45d6-8a16-82b744f2257e)

Task 2.d: Write to the TUN Interface

Yes,this packet is an ICMP echo request packet

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/4b40c5e8-3b7a-4993-92a9-22b940fc5b0e)

Task 3: Send the IP Packet to VPN Server Through a Tunnel

After modifing the code

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/2db6437a-7877-46f5-9779-606b8dd3da3c)

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/6ac25ca5-0874-42cb-a0c1-79fc49fea96d)

![image](https://github.com/ananthan05/Networking-Fundamentals-IP-/assets/140697378/c9136bad-13b0-4959-aa9d-7f7dff619f95)

![image](https://github.com/ananthan05/Networking-Fundamentals-IP-/assets/140697378/283e0aca-4fa7-44a9-a41b-b8bb6a515b03)


Task 4: Set Up the VPN Server

code after

* Create a TUN interface and configure it.

* Get the data from the socket interface; treat the received data as an IP packet.

*  Write the packet to the TUN interface.
```
import fcntl
import struct
import os
from scapy.all import *

TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000
TUN_IP = "192.168.53.98"

# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'lin%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)

# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))

# Set up the tun interface
os.system("ip addr add {}/24 dev {}".format(TUN_IP, ifname))
os.system("ip link set dev {} up".format(ifname))
IP_A = "10.0.2.6"
PORT = 9090
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.bind((IP_A, PORT))
while True:
    data, (ip, port) = sock.recvfrom(2048)
    print("{}:{} --> {}:{}".format(ip, port, IP_A, PORT))
    pkt = IP(data)
    os.write(tun, bytes(pkt))
 ```



The packet trace on Host V is as seen below

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/d6e0420a-1119-46c2-afd2-5b26810dc930)

As seen, Host V receives the echo request packets from the Host U / VPN Client, meaning that the task was performed successfully

5 Task 4: Set Up the VPN Server

* Please modify tun_server.py, so it can do the following:

* Create a TUN interface and configure it.
```
#!/usr/bin/python3

import fcntl
import struct
import os
from scapy.all import *

TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000
# The IP address is set so that it is on the same subnet
# This is not the IP address that is set on the tun_client
TUN_IP = "192.168.53.98"

# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
# The tun interface name should match the name set on the tun_client
ifr = struct.pack('16sH', b'Ananthan%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)

# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))

# Set up the tun interface
os.system("ip addr add {}/24 dev {}".format(TUN_IP, ifname))
os.system("ip link set dev {} up".format(ifname))

IP_A = "0.0.0.0"
PORT = 9090

sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.bind((IP_A, PORT))

while True:
  data, (ip, port) = sock.recvfrom(2048)
  print("{}:{} --> {}:{}".format(ip, port, IP_A, PORT))
  pkt = IP(data)
  print("Inside: {} --> {}".format(pkt.src, pkt.dst))
```
* Get the data from the socket interface; treat the received data as an IP packet.

* Write the packet to the TUN interface

```
#!/usr/bin/python3

import fcntl
import struct
import os
from scapy.all import *

TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000
# The IP address is set so that it is on the same subnet
# This is not the IP address that is set on the tun_client
TUN_IP = "192.168.53.98"

# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
# The tun interface name should match the name set on the tun_client
ifr = struct.pack('16sH', b'uk%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)

# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))

# Set up the tun interface
os.system("ip addr add {}/24 dev {}".format(TUN_IP, ifname))
os.system("ip link set dev {} up".format(ifname))

IP_A = "0.0.0.0"
PORT = 9090

sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
# bind the socket to the specified port
sock.bind((IP_A, PORT))

while True:
  data, (ip, port) = sock.recvfrom(2048)
  print("{}:{} --> {}:{}".format(ip, port, IP_A, PORT))
  # treat the received data as an IP packet
  pkt = IP(data)
  os.write(tun, bytes(pkt))
```
Before running the modified tun server.py, we need to enable the IP forwarding. Unless specifically configured, a computer will only act as a host, not as a gateway. VPN Server needs to forward packets between the private network and the tunnel, so it needs to function as a gateway. We need to enable the IP forwarding for a computer to behave like a gateway. IP forwarding can be enabled using the following command:



