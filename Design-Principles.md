## **In Theory**

The fundamental idea of IoT is to embed smart objects (devices with sensors and communication technologies) in our environment.

We observed the following **three design principles** during the development of our IoT application:

**Invisibility:**

* Technology works in the background, i.e. the user does not use technology separately / not in addition to the object
* No separate GUI

**Manual override:**

* User intervention overwrites automatic settings
* Manual priority must be recognized and accepted by the system

**Feedback:**

* Invisibility should not go so far that system states are no longer traceable
* Invisible technology vs. traceability of behavior

The fitting of our solution was checked with regards to these design principles in the evaluation phase.

## **Our implemenation _Helpy_:**

**Invisibility:**
* Sensors measuring air quality in the background 
* Countdown for ventilation and drinking reminder running in the background  

**Manual override:**
* In case of ventilation reminder user can choose to accept (Joystick right - Countdown starts) or ignore (Joystick left - ignore)
* In case of drinking reminder user can choose to accept (Joystick right - start drinking) or ignore (Joystick left - ignore)
* Availability status can be changed manually by the user

**Feedback:**

Every action is followed by a visible feedback 
* Ventilation reminder: visible countdown in numbers from 5 to 0, smiley when countdown is over
* Availability status: red light - absent, green light - available, yellow light - break
* Drinking reminder: smiley when drinking finished 