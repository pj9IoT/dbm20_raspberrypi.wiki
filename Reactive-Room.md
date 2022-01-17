## **In Theory:**
A reactive room is equipped with sensors which measure and provide data. The system adheres to coded rules which are predefined based on domain knowledge. The data provided by the sensors are being processed by the rule system. The reactive room is following the three design principles invisibilty, manual override and feedback.
* Room 'reacts' in case of specified events based on coded rules e.g. ventilation alarm in case of critical air quality​
* User behaviour is initiated by technology​ e.g. actions are recommended by the system and carried out by the user 

## **Our implementation _Helpy_:**
The office is equipped with sensors which measure and provide data. The office and the work life are being supported and monitored by the integration of the _Helpy_ rules system.
* Air quality by sensors of the raspberry pi which monitor the air humidity in the room and which react when > 68% / < 43%
* Drinking regularly by a time based reminder
* Updating availibilty status ​by Joystick actions 

### The _Helpy_ techonolgy:
* ​Sensors: air humidity, Joystick
* Actor: LED display

## The _Helpy_ rules system:
* air humidity > 68% / < 43% --> 