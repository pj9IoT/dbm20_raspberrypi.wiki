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
* Push/Pull - connects nodes in a fan-out / fan-in pattern that can have multiple steps, and loops
* Publish/Subscribe - connects a set of publishers to a set of subscribers
* Request/Response - connects a set of clients to a set of services


Publisher = sender of messages, recipients are not directly named Subscriber = potential recipients who specify which messages they want to receive How it works Messages are characterized in classes Publisher and subscriber classify their messages according to these classes Exchange takes place via a shared message queue (Msg. Queue)
Publishers and subscribers register with a message broker Delivery addresses Specification of the classes they are interested in
Message Broker = MQTT Broker

Translated with www.DeepL.com/Translator (free version)

Push: Sender initiiert den Nachrichtenaustausch  Stellt die Nachricht zur Verfügung, überlässt es einer anderen Instanz, die Nachricht an den/die Empfänger auszuliefern  Informiert zuerst bekannte / unbekannt Empfänger, dass Nachrichtenaustausch



### Data transfer:

Publisher = Sender von Nachrichten, Empfänger sind nicht direkt benannt Subscriber = potentielle Empfänger, die angeben, welche Nachrichten sie empfangen wollen Funktionsweise  Nachrichten werden in Klassen charakterisiert  Publisher und Subscriber klassifizieren ihre Nachrichten gemäß dieser Klassen  Austausch erfolgt über eine gemeinsame genutzte Nachrichtenschlange (Msg. Queue)​
Publisher und Subscriber melden sich bei einem Message Broker an  Auslieferungsadressen  Angabe der Klassen, für die sie sich interessieren​
Message Broker = MQTT Broker​
Topic based  Nachrichten werden in benannte Themen unterteilt  Publisher senden Nachrichten unter diesem Thema in den entsprechenden Kanal der Msg. Queue (Publisher def. Thema)  Subscriber unter​
Datentransport = Sporadisch  Daten kommen in zufälligen Intervallen  Es werden jeweils wenige Daten / Nachrichten ausgetauscht​


**References:**

> https://www.networkworld.com/article/2165483/indirectly-connected-to-the-internet-of-things.html

> https://en.wikipedia.org/wiki/Messaging_pattern
