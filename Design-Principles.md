# **In Theory**

The fundamental idea of IoT is to embed smart objects (devices with sensors and communication technologies) in our environment.

We observed the following **three design principles** during the development of our IoT application:

### **Invisibility:**

* Technology works in the background, i.e. the user does not use technology separately / not in addition to the object
* No separate GUI

### **Manual override:**

* User intervention override automatic settings
* Manual priority must be recognized and accepted by the system

### **Feedback:**

* Invisibility should not go so far that system states are no longer traceable
* Invisible technology vs. traceability of behavior

# **Our implementation @_Helpy_**

The fitting of our solution was checked with regards to these design principles in the evaluation phase.

### **Invisibility:**

* Sensors are measuring the air quality in the background 
* Countdown for ventilation and drinking reminder is running in the background  

### **Manual override:**

* Ventilation reminder: the user can choose to accept (Joystick right - countdown starts) or ignore (Joystick left - ignore) the reminder 
* Drinking reminder: the user can choose to accept (Joystick right - start drinking) or ignore (Joystick left - ignore) the reminder
* Availability status: the status can be changed manually by the user via the Joystick

### **Feedback:**

Every action is followed by a visible feedback. 
* Ventilation reminder: visible countdown in numbers from descending 5 to 0 displayed, :smile: displayed when countdown is over
* Availability status: red light = absent, green light = available, yellow light = break
* Drinking reminder: smiley :smile: displayed when drinking completed 