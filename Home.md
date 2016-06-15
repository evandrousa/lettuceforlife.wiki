Welcome to the lettuceforlife wiki!

Please visit the Instrutable page for full step by step instructions of how to build this device
[http://www.instructables.com/id/Lettuce-for-Life-Arduino-101-Based-Automated-Contr/step13/Main-Loop-All-sensors-together/](http://www.instructables.com/id/Lettuce-for-Life-Arduino-101-Based-Automated-Contr/step13/Main-Loop-All-sensors-together/)


***


SUMMARY
A device that can be used to control up to 4 different Hydroponic/Aeroponic Systems at once. The device will control the components of the system and will display notification to a LCD screen and allow the user to customize settings via Bluetooth. This system will be user friendly and optimized for fast growing so that even the least experienced user can grow lettuce with minimal maintenance required.

AUDIANCE
The instructable was put together to help:
```` A tech/computer person who is interested in growing plants in water(Myself)````
```` A traditional gardening(soil) person interested in converting their crops to DWC(Deep Water Culture)````
```` A DWC person interested in automating the process````
```` An agricultural/farming person that wants to implement new technology into their crops````
```` Last but not least, the Curious George````

INSPIRATIONAL VIDEOS
Backyard aeroponics: self-sustaining farm for Wisconsin - https://www.youtube.com/watch?v=H4gsnFJRAB0
Hydroponics vs Aeroponics vs Soil - https://www.youtube.com/watch?v=vlANYrr4g5Q

BACKGROUND
I do not have a garden or experience with growing plants. I'm just a computer geek that decided to quickly grow plants without soil inside my apartment. What inspired the lettuce for life project was the idea of regrowing lettuce. After learning about DWC(Deep Water Culture), I decided to start this Instructable because I found lots of information about DWC, but not a lot about the automation of the systems.

GROWING PLANTS
I decided to use 5 Gallons buckets to build a Hydroponic and an Aeroponic system that will be monitored by the Arduino device. I will show you how to build the device and both bucket system. If you have an existing DWC system, you can focus on the automation steps to add some automation to your system.

DEVICE DESIGN
The design has been inspired by power strip packet sniffer article from lifehack.com. Here is the Amazon Link to the exact powerstrip used. This one should work as well. You can come up with your own device design that does not require you to tamper a powerstrip. For example, using a plastic electrical junction box is a better option for those who do not know much about electricity. Quick warning: AC current can kill you. I would not recommend anybody to follow a tutorial on the internet that deals with something that kills, like electricity, if they do not have basic understanding of it.

TECHNOLOGY

For this project, I chose the $30 Arduino 101 board because it comes with a tiny, low-power Intel Curie module with built-in Real Time Clock(necessary for timer), and built-in Bluetooth. There is also a in built-in Gyroscope, but we will not be using it. I will break this Instructables down to the enabling of each component per step page. Finally, a step for the master code that used to pull information from all the sensors every 5 seconds.
Here is a preview list the components used for automation:
`````Intel Arduino 101`````
`````OLED LCD Screen`````
`````Solid State Relay`````
`````Humidity and Temperature Sensor`````
`````Light Sensor`````
`````Water level sensor`````
