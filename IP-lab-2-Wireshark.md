1. Ping command sends a small message, called a "ping packet," to the target computer. The target computer then responds back to your computer with another message.

a.Use ping on google.com

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/29fc6b73-2fe1-4d6b-95ce-0e494cf3e40c)

b.sending  8 packets to check the output over google.com

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/338c08f9-129d-4673-99ae-fb41031bb227)

c. When you ping the localhost we are sending ping packets to our own computer, and it responds back to itself. It's a basic step is to troubleshoot the network-related issues and understanding whether the problem lies within your local system or external network connectivity.

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/1dc4c0bb-416c-4586-9396-bc283523b32f)

2.
a. Tracert over google.com

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/a5beee06-1210-4c30-a221-844e4aefa3a3)

b. tracert -d google.com

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/878b9957-1ae0-4703-a586-8dee1f2f5502)

1. How many hops is your machine away from google.com?

  10 hopes

2. NO,  output is not same as the first time hopes increased

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/35139f0e-2023-49a8-aca9-b33390b1e20b)

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/bcd5165c-64d1-4099-92a2-5e2e260a592b)

3.
a. Information about the routing table

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/6a3ed1ef-3404-458a-8c8f-0088bb5b2555)
![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/87ef149b-0578-4d68-9bb6-091da2ea0b38)

b. Information about ethernet statistics

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/fc2e6e57-bb1c-4667-90c6-e65d9c650c69)
![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/9e3e884a-6a04-4bba-8519-0153c5d2a3c3)
![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/7f4c05f6-2c5f-4fb4-bbf0-a3ceb785c9cb)
![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/205cc5e4-5a96-4b35-99f2-0fb2adeb30ef)
![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/1662ed3e-0fd2-4d70-b7fb-1bf8a2c913fa)


4.The purpose of NSLOOKUP (Name Server Lookup) is to help you find information about a domain or IP address on the internet. It is a command-line tool or utility used to query DNS (Domain Name System) servers to translate domain names into IP addresses or vice versa.

a. The internet address is 192.168.93.131

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/6b27b460-b135-481f-b80e-e9d94c3d51b2)

b.The mail exchanger for the domain google.com is smtp.google.com

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/b7562b3e-89e5-4758-a1d5-39bd902f3cc4)

c. Name:    I-AM-ELB-01-882940732.ap-south-1.elb.amazonaws.com

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/117ee1b2-efb5-40ea-8d90-17f4fb1c4aa4)

5.ARP is used to find the physical hardware address (MAC address) of a device on a local network when you know its IP address.
And RARP is the reverse of ARP. While ARP is used to find the MAC address when you know the IP address, RARP is used to find the IP address when you know the MAC address.

a.

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/c4c6c01f-5eda-4c3e-8612-f3d73a3d98e0)

b.

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/60b8bcf9-1583-49e1-a9f8-8f3e6b78a5fc)

c.

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/276055e1-13d4-49da-a5da-5e4adc528787)

d.

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/3d191855-0f32-4224-9c48-8ae8892a1a1d)


6.

 a.

![WhatsApp Image 2023-07-31 at 21 13 47](https://github.com/ananthan05/networking-fundamentals/assets/140697378/8ae828a3-2eb0-4be9-9a1a-acbb0fbcc994)

 b.

![WhatsApp Image 2023-07-31 at 21 13 47](https://github.com/ananthan05/networking-fundamentals/assets/140697378/3b735abf-94de-4777-bbcf-5e17edea5042)


7. Wireshark

1
a. data transferred

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/e3effc66-921f-4fb1-a1fc-16f8f3d3ce74)

b. the source and destination IP of that log

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/9aa3313f-8fb9-4d08-9519-2f2bea83f254)

c.The Data length (Bytes) and verify the checksum status on destination.

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/7122c514-720f-49ea-aea4-9b8f36230914)

2
a. 1.jpeg

b.

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/9263742c-cfca-4a5e-ba1b-b14589792960)

c.

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/9087f70f-da15-4fc6-9a5c-288e39a71c26)

3
a.LIMBO

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/2792441a-b3f3-4c2b-9d6f-1caeeaa4fe15)

b.call id

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/2e6f805e-d68b-4517-b34c-619a330bb7f0)

4

Bluetooth devices communications

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/d4c6fcee-65df-4b98-80d6-012be49d6521)

a.

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/ee58d6d3-5b34-4164-a731-986fc9db4c64)


b.

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/2cdd4826-d22e-4f17-bfa1-636ac76f722a)

c.

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/248bc486-27c9-4857-a86f-c8b2fab78ae7)






