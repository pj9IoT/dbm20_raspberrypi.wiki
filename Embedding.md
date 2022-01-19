Barnaghi et al. (2013) describe IoT as “technologies and solutions that enable integration of real world data and services into the current information networking technologies […]”.

## General Concept of embedding in IoT

Today the internet is getting extended and connections, communication, and inter-networking between devices and physical objects are provided. These physical objects (things) are integrated in the internet providing the internet of things (IoT). Resulting those “physical items are no longer disconnected from the virtual world, but can be controlled remotely and [...] act as physical access points to Internet services. An Internet of Things makes computing truly ubiquitous (Mattern & Floerkemeier, 2010).” 

As computers are getting cheaper, more performant and smaller in very short intervals, the integration into almost every part of our real world is possible. Today computers are embedded in objects of the real world without being directly perceived as computers anymore. Therefore, objects and processes can be controlled remotely without requiring an operating person on site which is leading to innovative use cases with changed work routines due to the use of IoT.

The objects in the IoT become smart objects by embedding computers or sensors capturing the environment of the object and interactions with the object while the objects are still fully recognizable and usable in their original purpose. 
>The embedded computers enable the use of internet services, connecting the thing with the internet, other things and people. Therefore, the embedding takes not only place in the object itself but also highly effects routines in the use of the object.

## Embedding in the _Helpy_ MVP

In our _Helply_ MVP the Raspberry PI is embedded into the environment (reactive room), e.g. measuring the air humidity in the room and providing data. If the air humidity is above  68%  or below 43% _Helpy_ reacts with a notification reminding the user to adjust the humidity by ventilating the area which is leading to a change in the user´s routine. (see [Reactive Room](https://github.com/pj9IoT/dbm20_raspberrypi/wiki/Reactive-Room) for more information)

The second use case (drinking/ventilation) is time based while the third use case (available status) currently requires an interaction with the Raspberry PI.

Therefore, the _Helpy_ MVP is currently not embedded into an object since the Raspberry PI is the computer/sensor and a smart object at the same time. Therefore, embedding the Raspberry PI into an object (e.g. the office table) is a perspective which is not implemented in the MVP yet.

>A requirement for embedding _Helpy_ appropiatly into a thing is the communication via internet in order to connect multiple _Helpy´s_. Since _Helpy_ is communicating via local host in our MVP the communication via MQTT broker is a perspective for a further iteration. (also see [Perspectives](https://github.com/pj9IoT/dbm20_raspberrypi/wiki/Perspectives-for-further-development) for more information)

## Embedding in a thing affecting the routine 

**Perspective: Embedding _Helpy_**

As described in the previous section, the embedding of _Helpy_ in an object represents a next iteration step in perspective. Our MVP already contains use cases that affect the routines of the user in the reactive environment (also see [Reactive Room](https://github.com/pj9IoT/dbm20_raspberrypi/wiki/Reactive-Room)). However, this effect could be amplified by embedding _Helpy_ in a thing. In the future, for example, _Helpy_ could be integrated into the desk using sensors to interpret the environment. 

By embedding _Helpy_ into the desk, _Helpy_ could use vibrations triggered by typing on the keyboard on the desk to determine whether someone is busy at the moment and automatically set the availability in MS Teams to busy. This would allow the user to take shortcuts without having to interact directly with _Helpy_. Therefore, the thing (desk) becomes part of the work routine and interprets the office environment independently without the user having to operate the program. Thus, the user does not have to leave his context (e.g. switch between MS Word and MS Teams to change the status).

>Of course, various other use cases are also conceivable through embedding _Helpy_, which would also affect the routines

**Reactive Environment**

Reactive environments consist of a certain space which got enhanced by embedded systems like sensors and other smart objects connected via a network. Users in reactive environments have the possibility to act on which smart objects are going to react. The users action in the environment triggers the environment interpreting the action, which allows the user to take shortcuts (e.g. room temperature to low, automatically adjust the thermostat). This is affecting the routine in a positive way by saving time for the user and helping him to stay healthy without leaving the context.

***

**References**

> Barnaghi, P., Sheth, A., & Henson, C. (2013). From Data to Actionable Knowledge: Big Data Challenges in the Web of Things [Guest Editors’ Introduction]. IEEE Intelligent Systems, 28(6), 6–11. https://doi.org/10.1109/MIS.2013.142

> Decker, C. (2021). Digital Business Management, Module IoT, The Internet of Things.

> Mattern, F., & Floerkemeier, C. (2010). From the Internet of Computers to the Internet of Things. In K. Sachs, I. Petrov, & P. Guerrero (Hrsg.), From Active Data Management to Event-Based Systems and More (Bd. 6462, S. 242–259). Springer Berlin Heidelberg. https://doi.org/10.1007/978-3-642-17226-7_15



