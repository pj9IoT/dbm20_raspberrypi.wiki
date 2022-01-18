> In this chapter about IoT Integration the focus is on how distributed devices are integrated into the smart office solution Helpy. We focus on communication, data transfer and messaging

### Communication:

There are two types of connections that smart devices things use to connect to the Internet: 

* **Direct**, where the smart device can talk as a client in more-or-less real time to whatever remote online application or a server.
* **Indirect**, where communication to the IoT is mediated by some method other than IP.

The raspberry pi has a Wlan module which makes it capable of connecting to the internet. It is a **direct communication** of the IoT device (raspberry pi with sensehat) which is connected directly via IP with the local network (gateway = WLAN router) and through that local host to the computer as well. 
In case of further enhance the smart solution Helpy there would be a IoT platform in addition (MQTT Broker).
![IoT Integration](https://user-images.githubusercontent.com/97231459/149945066-2ff553b4-2f92-4bf7-97ad-906ce25af1c6.jpg)

Source graphic: Own graphic - referring to Digital Business Management, Module IoT, 08 IoT Platforms



### Message exchange pattern:

There are three types of message exchange pattern that smart devices can use for exchanging information:
* **Push/Pull** - connects nodes in a fan-out / fan-in pattern that can have multiple steps, and loops
* **Publish/Subscribe** - connects a set of publishers to a set of subscribers
* **Request/Response** - connects a set of clients to a set of services

In the current status of Helpy the message exchange pattern would be **Push**. Helpy is pushing the outcome to the user or showing the message on the sensehat as the information output.
In case of further enhance and connection of the smart solution Helpy to a MQTT Broker the message exchange pattern would be set to Publish/Subscribe, where more team members can publish and subscribe to the broker in order to give or get information on certain topics or use cases. 


### Data transfer:

Publisher = Sender von Nachrichten, Empfänger sind nicht direkt benannt Subscriber = potentielle Empfänger, die angeben, welche Nachrichten sie empfangen wollen Funktionsweise  Nachrichten werden in Klassen charakterisiert  Publisher und Subscriber klassifizieren ihre Nachrichten gemäß dieser Klassen  Austausch erfolgt über eine gemeinsame genutzte Nachrichtenschlange (Msg. Queue)​
Publisher und Subscriber melden sich bei einem Message Broker an  Auslieferungsadressen  Angabe der Klassen, für die sie sich interessieren​
Message Broker = MQTT Broker​
Topic based  Nachrichten werden in benannte Themen unterteilt  Publisher senden Nachrichten unter diesem Thema in den entsprechenden Kanal der Msg. Queue (Publisher def. Thema)  Subscriber unter​
Datentransport = Sporadisch  Daten kommen in zufälligen Intervallen  Es werden jeweils wenige Daten / Nachrichten ausgetauscht​


**References:**

> https://www.networkworld.com/article/2165483/indirectly-connected-to-the-internet-of-things.html
> https://en.wikipedia.org/wiki/Messaging_pattern
