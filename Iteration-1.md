## Development method

Bootstrapping:

"start small and develop the technology during the understanding and learning phase."

--> the development team has choosen this approach to start with small ideas and functions. These basic functions are then going to be more detailed and developed over the time. This approach makes sure to have a working version all the time.

The development team furthermore decided to divide the development process into 3 iterations.


## Technologies and services used and their interaction

First of all we started with the composition of the Raspberry Pi 4 and the installation of the Sense Hat on the top of the Raspberry Pi. It was simple to mount it with four screws.
After the hardware installation we downloaded the Pi OS light from the following website: [raspberripi.com](https://www.raspberrypi.com/software/)
 
Before we were able to install the operating system we had to create an image with Balena Etcher. Afterwards we installed the image at the delivered SD card.

In the next step we connected the Pi with the internet router via LAN cable. After discovering the IP address of the Raspberry Pi in the router we set up the SSH connection to get access to the Raspberry PI for the first time .
With Linux commands we installed the Raspberry Pi OS light. After this step we connected the Raspberry Pi via local Wifi to ensure a more convinient usage.

For further convinient usage of the Raspberry Pi we also installed Pip and Vim as well as Mosquitto. 
The coding was almost performed in Atom and copied later to the file system of the Raspberry Pi to run the script.

## Code versions
After everything was set up, the development team was able to start with the first code versions.
Since the development is a team of 3 people with two hardware devices we also used the free sense hat emulator: [Trinket](https://trinket.io/sense-hat)

### v1.0 - IoTlikeaHHZ.py
[Code v1.0](https://github.com/pj9IoT/dbm20_raspberrypi/blob/main/v1.0%20-%20IoTlikeaHHZ)

In our first try we started to show a message on the LED display of the sense hat.

### v1.1 - first_try.py
[Code v1.1](https://github.com/pj9IoT/dbm20_raspberrypi/blob/main/v1.1%20-%20first_try)

After succesfully testing of the display we started to check the different sensors by implementing the status colours related to a movement of the sense hat (code version: v1.1 - first_try.py).
In v1.1 we realized that some of the sensors are not usable for practical use cases. E.g. using the natural body temperature of a human hand to change the colour of the LED display.
Reason: The sensor is getting too warm already only because of the normal usage of the device.

### v1.2 - MQTT_HiveMQ_try.py
[Code v1.2](https://github.com/pj9IoT/dbm20_raspberrypi/blob/main/v1.2%20-%20MQTT_HiveMQ_try.py)

This version was a try to connect one device with another device. It worked for an easy connection in the wifi network at home. We did not further developped this function because we decided to focus on the main MVP functions, starting with the next version in iteration 2.


**References**
> Digital Business Management, Module IoT, 05 IoT Anwendungen, Page 25