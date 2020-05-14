# **VOICE CONTROLLED SMART ROBOT CAR USING MIT APP INVENTOR**

# Introduction:

In this project we are going to develop the below,

•	With the help of smart robot car sensor values are read from a particular sensor which are displayed in the MIT App.

•	Robot car is controlled with voice commands and MIT App interface.

# Main Objectives:

•	Smart Robot must read the values of the DHT and Light sensors in its movement.

•	Arduino is used to connect the sensors and send the values to the MIT App Inventor installed in the Android device.

•	Whenever the sensors values are beyond the threshold limits, robot car alerts with the help of buzzer and LED.

•	The robot must follow basic voice commands from user and act accordingly. Additionally, robot car can be controlled with the buttons from MIT App Interface.

# Components:

•	Assembled Robot Car

•	Arduino UNO

•	Light Sensor

•	DHT Sensor

•	LED’s

•	Buzzer

•	Bluetooth Module

•	Bread Board

•	Connecting Wires

# Software Requirements:

•	Arduino

•	MIT App Inventor

# Implementation:

•	First step is to assemble the Elegoo smart robot.

•	Connect the DHT, light sensors to the Arduino UNO of Elegoo Robot. Connect the sensors to the empty pins of the robot and check the connections.

•	Code is written to display the sensor values in the Arduino serial monitor 

•	We have created an app interface using MIT to control the robot and also to print the data from the sensors.

•	This data is coming dynamically from sensors and the app will display the same values that are coming from the sensors.

•	The next part is we are setting up MIT app interface which has got buttons to control the robot movement. When we press particular button, the robot accepts that command and moves accordingly.

•	The main feature is we have included voice controlling system in our project that is, we made use of speech recognizer in MIT app and we have controlled the robot using voice commands.

•	Whenever we speak into the speech recognizer it sends these commands to Bluetooth which in turn communicates with Arduino Code, then code returns the appropriate actions to Bluetooth and it activates the system based on the commands.

•	In addition to the above we have included alert system in our project ,that is when the values of sensor are beyond the threshold values, alert system gets on and pops up the beep sound with the help of buzzer also LED starts glowing to indicate the alert. 

•	This is how we have implemented the voice-controlled robot using MIT App.

# Results and Output Images:

•	Sensor values are read by Elegoo smart robot which are displayed in app interface and alerts for the threshold values.

![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/PROJECT/Documentation/Image%209.jpeg)

![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/PROJECT/Documentation/Image%208.jpeg)

![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/PROJECT/Documentation/Image%2010.jpeg)
       
# Conclusion:

•	In this project we have learned how to assemble an Elegoo robot and how to work different sensors with Elegoo robot and taking that sensors value dynamically.

•	And we learned how to create a MIT app inventor to control all the sensor data and also how to control robot with MIT app.

•	We learned how to use speech recorder in MIT app to control robot with voice.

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

 https://youtu.be/_0uqWF20zJY

