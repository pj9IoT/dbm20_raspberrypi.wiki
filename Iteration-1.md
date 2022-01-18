## Development method

Bootstrapping:

"start small and develop the technology during the understanding and learning phase."

--> the development team has choosen this approach to start with small ideas and functions. These basic functions are then going to be more detailed and developed over the time. This approach makes sure to have a working version all the time.

The development team furthermore decided to divide the development process into 3 iterations.


## Technologies and services used and their interaction

First of all we started with the composition of the Raspberry Pi 4 and the installtion of the Sense Hat at the top of the Pi. It was really simple to mount it with four screws.
After the hardware installation we've downloaded the Pi OS light at the following website: https://www.raspberrypi.com/software/
 
Before we're able to install the OS we had to create a image with Balena Etcher. Afterwards we've installed the image at the delivered SD card.

In the next step we connected the Pi with the internet router via LAN-cable. After discovering the IP-adress of the Pi in the router we've set up the SSH connection to get the first time access to the PI.
With Linux commands we've installed the Pi OS light. After this step we've connected the Pi via the local Wifi to ensure a more convinient usage.

For further convinient usage of the Pi we've also installed Pip, Vim as well as Mosquitto. 
The coding was almost performed in Atom and copied later to the file system of the Pi to run the script.

## Code versions
After everything was set up, the development team was able to start with the first code versions.
Since the development is a team of 3 people with two hardware devices we also used the free sense hat emulator: https://trinket.io/sense-hat

### v1.0 - IoTlikeaHHZ.py
[Code V 1.0](https://github.com/pj9IoT/dbm20_raspberrypi/blob/main/v1.0%20-%20IoTlikeaHHZ)

In our first try we started to show a message on the LED display of the sense hat.

### v1.1 - first_try.py
[Code V 1.1](https://github.com/pj9IoT/dbm20_raspberrypi/blob/main/v1.1%20-%20first_try)

After succesfully testing of the display we started to check the different sensors by implementing the status colours related to a movement of the sense hat (code version: v1.1 - first_try.py).
In v1.1 we realized that some of the sensors are not usable for practical use cases. E.g. using the natural body temperature of a humans hand to change the colour of the LED display.
Reason: The sensor is getting too warm already only because of the normal usage of the device.

### v1.2 - MQTT_HiveMQ_try.py
[Code V 1.2](https://github.com/pj9IoT/dbm20_raspberrypi/blob/main/v1.2%20-%20MQTT_HiveMQ_try.py)

This version was a try to connect one device with another device. It worked for an easy connection in the wifi network at home. We did not further developped this function because we decided to focus on the main MVP functions, starting with the next version in iteration 2.


**References**
> Digital Business Management, Module IoT, 05 IoT Anwendungen, Page 25