1. Use RIP protocol to enable the communications between all the systems.

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/871bab79-060f-4a25-aabe-349e0831d169)

Rip config for router 0

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/601ec4ce-6959-41b7-b578-177f9d550ef9)

Rip config for router 1

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/ef6667fa-7594-4b6d-9d1d-fa5ba1c8f796)


Rip config for router 2

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/560a81e0-08b9-4c9e-b5ca-ab549243ddb2)

2.Use ACL to Block the traffic from one whole network (A) to an individual host (B1) in the other network(B). Except for the individual host(B1), other hosts (B2) from that network(B) should receive the traffic from the same source network(A).

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/49e239cc-7219-4341-a25f-98db1c434635)

*From  A1 in network (AB1)   to B1 in nerwork (AB2)

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/6fa14673-d1f4-46a6-9180-d89613feb42f)

message is not  transferring to B1 form AB1 network .


*From  A2 in network (AB1)   to B1 in nerwork (AB2)

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/40795d72-e7e2-4353-8cc7-652dadb0bf71)
  
message is  transferring to B2 form AB1 network and message is not  transferring to B1 form AB1 network .

3.Configure telnet connection on any one of the routers. After this configuration, all systems should be able to take telnet of that router. 

Configure telnet connection in AB3 router (192.168.3.1)

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/af7b2230-4163-49a9-806b-5f0ba9553b37)

accessing  ACL via C1(192.168.3.2) in AB3 network (192.168.3.1).

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/a8d0b22e-518c-4cc8-8da4-f8f3834e3775)

accessing  ACL via (192.168.1.3) in AB1 network (192.168.1.1).

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/5c95785b-bbba-4a46-8b96-945791d6851f)

4.Create an ACL rule to block any one network from accessing only the telnet protocol of that router. But all other devices from other networks should be able to take telnet after this rule.

accessing  ACL via (192.168.2.3) in AB1 network (192.168.2.1) and blocked AB1 network from AB3.

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/2cc8049b-bf0f-45a4-94c2-02dc6b4257b6)

*From  C2 in network (AB3)   to A1 and A2 in nerwork (AB1)

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/857ff8aa-62e9-40f0-b80d-2da9c7a7e85a)





