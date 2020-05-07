# SMART IOT HOME ENVIRONMENT

# Introduction:

In this lab we are going to create a smart home environment in which we are sending a sensor data to MIT app inventor and visualize it and to connect this system to Eleego robot.

# Components:

•	Eleego robot

•	Arduino Uno

•	any sensor

•	MIT app inventor

•	LEDs

•	Buzzer

# Implementation:

•	Ultrasonic sensor connected to robot and alert system is developed by writing code in the Arduino.

•	Once Ultrasonic sensor is connected with the Arduino and compiled the serial monitor will display the data of the ultrasonic sensor and this sensor data is sent to ultrasonic sensor using serialWrite syntax of Arduino into MIT app inventor.

•	Blocks are created in the MIT app inventor which allows the user to select a Bluetooth device and connect to it, when the Bluetooth is connected it pops up a notification that the data transmission has started and when the data transmission is ongoing, the app will plot a graph of the values that are displayed in the app, this is how we done the visualization of the sensor data.

•	Later on, when the off button is pressed, the data transmission and Bluetooth connection will be turned off.

•	In addition, this system is connected to Eleego robot, when the distance measured is above 300 the robot moves forward and when the distance measured is below 50 the alert system goes off and the robot moves backward, so that the collision can be avoided.

•	In this way the Smart IOT Home Environment is implemented.

•	The results are displayed below.
 
 ![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/Lab-2/Documentation/Image%201.jpeg)

![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/Lab-2/Documentation/Image%202.jpeg)

![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/Lab-2/Documentation/Image%203.jpeg)

![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/Lab-2/Documentation/Image%204.jpeg)

![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/Lab-2/Documentation/Image%205.jpeg)

![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/Lab-2/Documentation/Image%206.jpeg)

![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/Lab-2/Documentation/Image%207.jpeg)

![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/Lab-2/Documentation/Image%208.jpeg)

![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/Lab-2/Documentation/Image%209.jpeg)

![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/Lab-2/Documentation/Image%2010.jpeg)
 
# Limitations:

The only limitation we have in this is, to connect the Arduino with MIT app by using Wi-Fi module. So, Bluetooth module is used in place of it.

# Conclusion:

In this lab, MIT app is designed to visualize the sensor data and we can control the smart robot car using that data. Key take away is data visualization.

# Team members: 

1.	Keesari Shravyala

2.	Rajashekar Reddy Vemula

3.	Karishma Yallanki

4.	Sarath Manikonda

# Github Links:

Keesari Shravyala- https://github.com/Shravyala/IOT-Robotic-Programming

Karishma Yallanki- https://github.com/karishma78/Iot-robotic-programming

Rajashekar Vemula- https://github.com/vemula1802/IOT-Robotic-Programming

sarath Krishna- https://github.com/sm3mb/IOT

# Youtube Link: 

https://youtu.be/1WZHSHVwZyQ


