# Multiple _Helpy's_ - communication via MQTT Broker

To further enhance our smart office solution Helpy we have the opportunity to connect multiple raspberry pi's via a **MQTT Broker** (Message Queuing Telemetry Transport), such as **Hive MQ**, hosted on AWS Cloud. In this case devices and systems can be integrated remotely in a star topology, where the MQTT Broker represents the star and the central instance, **managing all request** and **forwarding of messages**, reducing the effort of administration and programming effort to a minimum.

As shown below in the network overview, the raspberry pi's with the sensehats can be subscribed to the MQTT broker to receive messages or **publish** information through it. All devices that are subscribed to the MQTT Broker can subscribe to certain topics. In our case we can **subscribe** smartphones of several team members to the broker in order to further enhance the smart office solution Helpy among bigger teams.Several **apps** are available to subscribe and receive messages directly on a **smartphone** as well. 

![IoTHHZ - Netzwerk Overview](https://user-images.githubusercontent.com/97231459/149768072-6e44678d-178c-4b61-91d7-75cab299e174.jpg)

Source graphic: _Own graphic - referring to Digital Business Management, Module IoT, 03 IoT Communication_

# Automated setting of the available status in teams via shortcuts/commands 

Another perspective for our MVP _Helpy_ could be the implementation of automated changing the available status directly in MS Teams dependent on actions and events triggered by the reactive environment of the thing (e.g. automated setting of the available status to "do not disturb" in MS Teams while the Raspberry PI/smart object is rotated 180 degrees or automated setting of the available status to "away" for a specific time after a period of 60 minutes for a break). The second approach could eventually be realized with an alarm, which is ended by a choice between "I need a break" setting the status to "away" or "I don't need a break" resetting the 60 minutes countdown.

This idea could be realized via an MS Teams API or by automated controlling of the MS Teams GUI via shortcuts and commands triggered by Helpy´s code. 

The second approach could be implemented as follows (each step represents an action run by the code to control the MS Teams GUI):

1.) If action is triggered (e.g. rotate the PI 180 degrees), press STRG+E (Windows) or Command+E (Mac), to open the search bar in Teams. 

2.) Execute one of the following commands, triggered by the action/event in the real environment/on the Raspberry PI:

_/available_ - Set your status to available.

_/away_ - Set your status to away.

_/busy_ - Set your status to busy.

_/call_ - Call a phone number or Teams contact.

_/dnd_ - Set your status to do not disturb.

3.) Hit Enter, the state will be set in Teams.

## Shortcuts for MS Teams:

https://support.microsoft.com/de-de/office/tastenkombinationen-für-microsoft-teams-2e8e2a70-e8d8-4a19-949b-4c36dd5292d2

Since there is no shortcut for the available status in Teams, the status has to be set via commands.

## Commands for MS Teams

https://support.microsoft.com/en-us/office/use-commands-in-teams-88f61508-284d-417f-a53d-9e082164050b

### Commands to set the status:

_/available_ - Set your status to available.

_/away_ - Set your status to away.

_/busy_ - Set your status to busy.

_/call_ - Call a phone number or Teams contact.

_/dnd_ - Set your status to do not disturb.

