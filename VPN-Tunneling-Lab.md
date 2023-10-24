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









