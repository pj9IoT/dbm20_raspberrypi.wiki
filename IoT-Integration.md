> In this chapter about IoT Integration the focus is on how distributed devices are integrated into the smart office solution _**Helpy**_. We focus on communication, data transfer and messaging

### Communication:

There are two types of connections that smart devices things use to connect to the Internet: 

* **Direct**, where the smart device can talk as a client in more-or-less real time to whatever remote online application or a server.
* **Indirect**, where communication to the IoT is mediated by some method other than IP.

The raspberry pi has a Wlan module which makes it capable of connecting to the internet. It is a **direct communication** of the IoT device (raspberry pi with sensehat) which is connected directly via IP with the local network (gateway = WLAN router) and through that local host to the computer as well. 
In case of further enhance there would be a IoT platform in addition (MQTT Broker) for the smart solution **_Helpy_**.
![IoT Integration](https://user-images.githubusercontent.com/97231459/149945066-2ff553b4-2f92-4bf7-97ad-906ce25af1c6.jpg)

Source graphic: _Own graphic - referring to Digital Business Management, Module IoT, 08 IoT Platforms_



### Message exchange pattern:

There are three types of message exchange pattern that smart devices can use for exchanging information:
* **Push/Pull** - connects nodes in a fan-out / fan-in pattern that can have multiple steps, and loops
* **Publish/Subscribe** - connects a set of publishers to a set of subscribers
* **Request/Response** - connects a set of clients to a set of services

In the current MVP of Helpy there is no message exchange pattern according to the above mentioned types. **_Helpy_** is showing the information to the user with the Sense Hat as a human-machine-interface (HMI).
In case of further enhance and connection of the smart solution _**Helpy**_ to a MQTT Broker like HiveMQ the message exchange pattern would be set to Publish/Subscribe, where more team members can publish and subscribe to the broker in order to give or get information on certain topics or use cases. 


### Data transfer:

There are three types of data transport:
* **Streaming**
* **Bulk**
* **Sporadically**

Data transfer is done **sporadically** in case the user is performing an action on the raspberry pi as the IoT device or the measures indicate something on the sensehat and request the user to take action.  


**References:**

> https://www.networkworld.com/article/2165483/indirectly-connected-to-the-internet-of-things.html
> https://en.wikipedia.org/wiki/Messaging_pattern
