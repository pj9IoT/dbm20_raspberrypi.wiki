>In this chapter of IoT communication the infrastructure, technologies and protocols are defined, used to connect IoT devices to each others, gateways and cloud platforms.

**Overview of involved network and gateways**

![Overview SSH](https://user-images.githubusercontent.com/97231459/149749073-cad604e7-424e-4867-a1c5-0297e459f0dc.jpg)

**Network standards:**

Connection is realized via **SSH (Secure Shell)**. This is a encrypted network connection that can be used to connect to a remote device or a device within a network. We used SSH to call terminal/ command lines from the raspberry pi and to run the program. SSH is the protocol we can gain access to the scripted program from the computer via a local host and communicate with the raspberry pi. 
Connection via our computer as a local host and the raspberry pi as our SSH client is done via **IP connection** over the **local network** and **Wifi** access. 

**Topology of network:**

Our SSH connection via IP is realized between the SSH server (Computer as local host) and the SSH client (Raspberry PI) via Wifi connection to the local network. All we need to know is the IP adress of the Raspberry Pi in the local network, which we can connect and communicate with. It is a **point-to-point direct connection** without any further waypoints like any messaging brokers, which would represent a star topology for instance.

**Operating mode:**



The operationg mode of this smart office solution is infrastructure-orientated, where the Raspberry Pi's are connected to a local network, representing the access point for communication, subsribing and publishing, with the MQTT broker via MQTT protocol. In case the Raspberry Pi's as smart objects could communicate directly with each other, access points like connection to local networks via Wifi would not be required. Mobile devises can change local networks for communiction with the MQTT Broker at any time. 

**Physical properties:**





