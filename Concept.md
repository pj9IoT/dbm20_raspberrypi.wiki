## Goal and MVP
The goal of the project was to make everyday office life more pleasant and easier for the individual through the Raspberry Pi equipped with a Sense Hat. In the context of the Reactive Office, requirements from everyday office life were therefore defined, which can be supported by the capabilities and possibilities of the Raspberry Pi with Sense Hat (hereafter Raspberry Pi).
 
The Sense Hat has various sensors, for example a thermometer, a speed sensor, a magnetometer and a humidity sensor. In addition it has an LED display through which the Raspberry Pi can communicate.
 
The MVP is a handy helper named _Helpy_ that monitors essential factors such as the user's water balance and air quality and regularly reminds the user to take breaks for drinking and ventilation. Furthermore, the user's availability status can be communicated easily and clearly. In the MVP, the availability status is only displayed on the own _Helpy_. Perspectively, the status should be communicated through interfaces (p. e. Microsoft Teams). Additionally, seperate _Helpys_ would be able to exchange the availability status via MQTT broker. For more information, visit [Perspectives](https://github.com/pj9IoT/dbm20_raspberrypi/wiki/Perspectives-for-further-development).

Advanced features such as coupling the presence status to applications like Microsoft Teams or Microsoft Outlook were not implemented in the MVP. The reason for this was that functionalities such as monitoring air quality and water balance were given higher priority. 

## Function Description
The Raspberry Pi is primarily operated via the built-in joystick. Here, as with the arrow keys on a computer keyboard, the options "up", "down", "left" and "right" are available.
 
As soon as the Raspberry Pi is supplied with power, the script starts and one pixel lights up permanently green. By an action with the joystick, the availability status can now be communicated and displayed. Only while the person is available, further actions will be performed by the Raspberry Pi. The following status settings are possible: 
* Joystick up: The person is available. A ticker "Hello" appears on the display, then the display lights up green. Actions such as monitoring the water balance and air quality are started. 
* Joystick to the right: The person is not available (pause). The ticker "Break" appears on the display, then the display lights up yellow. Actions such as water balance and air quality monitoring are not performed. 
* Joystick down: The person is not available (absence). The ticker "Good Bye" appears on the display, then the display lights up red. Actions such as water balance and air quality monitoring are not performed.

The state can be changed at any time by operating the joystick in a different direction.
 
There are fixed time intervals for each of the ventilation and drinking reminders. After the ventilation reminder interval (75 minutes) has expired, the shows a blue exclamation mark followed by a ticker "AIR!". If you want to follow the ventilation reminder, you can start the ventilation countdown (5 minutes) by pressing the joystick to the right. After the airing countdown, the display shows a ticker "Airing completed" followed by a smiling smiley. After that, the ventilation reminder interval is reset. 
If you do not want to follow the ventilation reminder, press the joystick to the left. This will ignore the ventilation reminder and display a ticker "Ignore". The ventilation reminder interval is reset again.

The drinking reminder proceeds similarly. After the drinking interval (60 minutes) has elapsed, the display shows a blue exclamation mark, followed by a ticker "DRINK!" and a sad smiley. By pressing the joystick to the left, the alarm can be ignored, the ticker "Ignore" appears. If the joystick is pressed to the right, the ticker "Drink!" appears and a smiling smiley is displayed. 
In both cases, the drink reminder interval is reset. 

When checking the air quality, the air humidity is also measured. If the humidity is measured higher than 68% or lower then 43%, the user is also prompted to ventilate the room. The alarm and operation is identical to the regular ventilation reminder.