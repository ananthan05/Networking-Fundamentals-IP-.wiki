1 Perform the steps steps to capture the DHCP traffic

a.

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/bc8e304a-9ad1-4b1e-b38d-6b6e2d90e166)

b. start capurating

c.

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/86533ea9-5daf-4d7d-afbb-f8fd00d45ab2)

d.
![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/88d58c40-b88c-43fe-8986-667c4371bc93)

e.

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/bb080f47-b0de-40d2-b5f5-65322d2107a6)

f.

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/c80015c7-f088-4c10-91b7-221b0e1df5c0)

g.Stoped Wireshark packet capture

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/8b8652c2-10fa-42b9-a455-86061ef756f4)

2. 

a.

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/63b62836-222a-47db-ade1-7749a299462a)

b.

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/5f620b9f-5965-4853-aac1-df1bf4943065)

c.

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/07c9640b-810a-4b6f-ad6a-389efd339d46)


d. 

 dicover

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/6a442de7-831c-4f22-b610-e00c8da6645c)

 request

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/3fc7e3fa-1595-40db-8e6f-98a2358f6980)

e.The Transaction-ID in each of the first four (Discover/Offer/Request/ACK) DHCP messages are

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/f42f3de7-1761-4395-a0ef-c7eefde2c842)

 The values of the Transaction-ID in the second set (Request/ACK) set of DHCP messages  are 

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/09d94f4c-94a4-4204-8f27-962d50683773)

Transaction ID, a random number chosen by the client, used by the client and server to associate messages and responses between a client and a server.

f.
Discover Src – 0.0.0.0, Dst – 255.255.255.255

Offer Src – 192.168.1.1, Dst – 255.255.255.255

Request Src – 0.0.0.0, Dst – 55.255.255.255

ACK DHCP – 192.168.1.1, Dst – 255.255.255.255

g. 192.168.178.36

h.

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/f4714355-1a27-4f99-80f6-559e8d4c19a7)
 
The DHCP message with “DHCP Message Type = DHCP Offer” contained the oddered IP

i. Since the IP is 0.0.0.0 it is telling us that there is no relay agent

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/4a3831cf-d965-4c07-9f58-793b3900e02c)

j.The router line indicates to the client what its default gateway should be. The subnet mask line tells the client which subnet mask it should use.

k. The client accepts the IP address given in the oﬀer message within the request message. After being oﬀered the IP address 192.168.1.101 in the oﬀer message, my client sent back a message further requesting that speciﬁc IP address.

l.The purpose of lease time is to tell the client how long they can use the speciﬁc IP address assigned by the server before they will have to be assigned a new one."!The lease time in my experiment is 86400 seconds or 1 day

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/08ab51b2-8249-4068-a3f1-51d1e39656ad)

m. The purpose of the release message is to release the IP address back to the server."!There is no veriﬁcation that the release message has been received by the server."!If the message is lost, the client releases the IP address, but the server will not reassign that address until the clients lease on the address expires.

n.

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/b8b39108-1090-46d0-adae-2ec10e5203e6)

Yes, the DHCP server will issue ARP requests. Before offering an IP address to a client, the DHCP server issues an ARP request to ensure that the offered IP address is not taken by another workstation.


