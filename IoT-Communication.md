>In this chapter of IoT communication the infrastructure, technologies and protocols are defined, which are used to connect IoT devices to each others, gateways and cloud platforms.

## Overview of involved network and gateways

![Overview SSH](https://user-images.githubusercontent.com/97231459/149749073-cad604e7-424e-4867-a1c5-0297e459f0dc.jpg)

Source graphic: _Own graphic - referring to Digital Business Management, Module IoT, 03 IoT Communication_

### Network standards:

Connection is realized via **SSH (Secure Shell)**. This is a encrypted network connection that can be used to connect to a remote device or a device within a network. We used SSH to call terminal/ command lines from the raspberry pi and to run the program. SSH is the protocol we can gain access to the scripted program from the computer via a local host and communicate with the raspberry pi. 
Connection via our computer as a local host and the raspberry pi as our SSH client is done via **IP connection** over the **local network** and **Wifi** access. 

### Topology of network:

Our SSH connection via IP is realized between the SSH server (Computer as local host) and the SSH client (Raspberry PI) via Wifi connection to the local network. All we need to know is the IP adress of the Raspberry Pi in the local network, which we can connect and communicate with. It is a **point-to-point direct connection** without any further waypoints like any messaging brokers, which would represent a star topology for instance.

### Operating mode:

The operating mode is about the communication infrastructure which contains the principles and technologies that enable smart objects to communicate and exchange data. The operating mode Helpy smart office solution is infrastructure-orientated. The raspberry pi and the computer are connected via Wifi to a local network. This represents the access point for communication and data exchange between wireless devices. It is the local network as the base, connecting all devices (computer and raspberry pi with sensehat). 

### Physical properties:

The raspberry pi is connected via Wifi to the local network (base as access point). For Wifi there is usually a standard of IEEE-802.11(b) with a frequency band of 2.4 GHz. In case of low band width there can be some interference due to other sources with interference at same band width (2,4 GHz), making the local network the single point of failure absolutely crucial for this smart home solution Helpy.


**References:**


> https://www.patton.com/solution/iot-communications/

> https://jankarres.de/2014/02/raspberry-pi-ssh-verbindung-aufbauen-und-ssh-verwenden/



