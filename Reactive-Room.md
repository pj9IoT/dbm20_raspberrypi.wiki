# **In Theory**
A reactive room is equipped with sensors which measure and provide data. The system adheres to coded rules which are predefined based on the domains knowledge. The data provided by the sensors are being processed by the rule system. The reactive room is following the three design principles invisibilty, manual override and feedback.
* Room 'reacts' in case of specified events based on coded rules e.g. ventilation alarm in case of critical air quality​
* User behaviour is initiated by technology​ e.g. actions are recommended by the system and carried out by the user 

# **Our implementation @_Helpy_**
The office is equipped with sensors which measure and provide data. The office and the work life are being supported and monitored by the integration of the _Helpy_ rules system.
* Air quality by sensors of the raspberry pi which monitor the air humidity in the room and which react when > 68% / < 43%
* Drinking / Ventilation regularly by a time based reminder
* Updating availibilty status ​by Joystick actions 

## The _Helpy_ techonolgy:
* ​Sensors: air humidity sensor, Joystick
* Actor: LED display

## The _Helpy_ rules system:
### 💨 Ventilation:
* if air humidity > 68% / < 43% then ➡️ ventilation alarm
* if time since last ventilation is > 75min then ➡️ ventilation alarm
* if ventialtion alaram is in progress and Joystick is pressed right then ➡️ countdown of 5min is started 
* if ventialtion countdown is finished then ➡️ reset ventilation alarm and output smiley
* if ventialtion alaram is in progress and Joystick is pressed left then ➡️ reset ventilation alarm
### 💧 Drinking:
* if time since last drinking is > 60min then drinking alarm
* if drinking alaram is in progress and Joystick is pressed right then ➡️ output smiley and reset drinking alarm 
* if drinking alaram is in progress and Joystick is pressed left then ➡️ reset drinking alarm 
### 🚦 Availibilty status:
* if Joystick is pressed up then ➡️ status available
* if Joystick is pressed right then ➡️ status break
* if Joystick is pressed down then ➡️ status absent


