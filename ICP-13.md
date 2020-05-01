# EELEGO ROBOT CONTROLLING USING MIT APP AND INTERFACING WITH ARDUINO

# Introduction:

In this ICP we are going to create an MIT app in the Android phone which can control the smart robot using Bluetooth module and also to connect raspberry pi with the Arduino UNO such that it reads the analog sensor data from Arduino and displays the output in Raspberry Pi. 

# Components:

•	Eleego robot

•	Raspberry Pi

•	Arduino UNO

•	Light sensor

•	Connector Cables

# Implementation:

•	Firstly, we need to have the completely setup Eleego Smart Robot Car. 

•	Connect the Bluetooth module to the robot car.

•	Go to the MIT App Inventor software and design the interface in such a way that it displays the buttons for Bluetooth connection, forward, backward, right, left, stop buttons.
 
 ![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/ICP-13/Documentation/MIT%20App%20Interface_1.jpeg)

![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/ICP-13/Documentation/MIT%20App%20Interface_2.jpeg)

![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/ICP-13/Documentation/MIT%20App%20Interface_3.jpeg)

![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/ICP-13/Documentation/MIT%20App%20Interface_4.jpeg)
 
 •	The same is displayed on the app which is installed in the Android phone.

![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/ICP-13/Documentation/MIT%20App%20Interface%20_Connection.jpeg)
 
•	Now connect the Bluetooth of MIT App with the Bluetooth of Robot Car.

•	Once the connection is established the robot car can be controlled with app interface buttons. When forward button is pressed the robot car moves in the forward direction, when stop button is pressed it stops immediately. Similarly, it moves in the backward, right, left positions accordingly.
 
![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/ICP-13/Documentation/Forward.jpeg)
 
![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/ICP-13/Documentation/backward.jpeg)

![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/ICP-13/Documentation/right.jpeg)

![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/ICP-13/Documentation/Left.jpeg)
 
•	This is how the MIT App controls the smart robot

•	Now, next is to interface the Arduino with Raspberry Pi. For this Arduino board is connected to Raspberry Pi and Raspberry Pi is connected to PC. And light sensor is connected to Arduino pins in order the read the values.

•	Programming is done is Arduino and code is uploaded into the board. 

•	The next step is to install the Raspberry Pi in the PC and run the Arduino in the raspberry Pi interface. The Arduino reads the light sensor values and displays in the serial monitor. Now the output of Arduino is given as input to the Raspberry Pi with interfacing. The interfacing code is compiled in the Pi and raspberry Pi displays the same output of Arduino board serial monitor.
 
 ![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/ICP-13/Documentation/Arduino%20Serial%20Monitor%20Output_1.jpeg)
 
![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/ICP-13/Documentation/Arduino%20Serial%20Monitor%20Output_2.jpeg)
 
![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/ICP-13/Documentation/Arduino%20Serial%20Monitor%20Output_3.jpeg)
 
![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/ICP-13/Documentation/Raspberry%20Pi_Output1.jpeg)

![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/ICP-13/Documentation/Raspberry%20Pi_Output2.jpeg)
 
![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/ICP-13/Documentation/Raspberry%20Pi_Output3.jpeg)

![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/ICP-13/Documentation/Raspberry%20Pi_Output5.jpeg)
 
•	This is how we can interface the Arduino with Raspberry Pi.

# Conclusion:

In this ICP we have learned how to control the Robot car with MIT App and interfacing the Arduino with Raspberry Pi.

**Limitation:**

Since the robot car Bluetooth module is not connecting, a separate Bluetooth module is used to connect to the smart robot.

# Team members: 
1.	Keesari Shravyala

2.	Rajashekar Reddy Vemula

3.	Karishma Yallanki

4.	Sarath Manikonda

# Github Links:

Karishma Yallanki- https://github.com/karishma78/Iot-robotic-programming

Rajashekar Vemula- https://github.com/vemula1802/IOT-Robotic-Programming

Keesari Shravyala- https://github.com/Shravyala/IOT-Robotic-Programming

sarath Krishna- https://github.com/sm3mb/IOT

# Youtube Link: 

https://youtu.be/DBkxvTXFn6E
