# Interfacing Arduino with Node-RED

In this part we are going to create our own nodes in node red and will be creating lower case and Celsius to Fahrenheit converter nodes in node red and we will be installing Arduino nodes into node red and implementing the traffic light system with the installed Arduino nodes.

# Required components:

•	Arduino
•	node red
•	node.js
•	code editor
•	bread board
•	LED
•	connecting wires
•	Arduino IDE

# Implementation:

•	First step is to create a node for that we should create a js file and a html file and a css file. After creating this package we should create the logic in the js file and html and css files to design the node and to integrate all these we should create a package.json file, and when we run this file in node.js in node red directory it creates a node that with logic we given to it.

•	Later that we should connect an input node to it should give the input through it, to generate the result we should attach message payload node at the other end of the function node. That’s how we get the output.

•	We can create a converter node in the same way too, the logic is only thing that different in different nodes.

•	Now, for installing Arduino nodes into the node red, go to manage palettes and search for Arduino nodes and then install them, now you can use the Arduino nodes for different packages.

•	To run an Arduino project or to interface Arduino with node red, we should deploy the standard firmata code in Arduino ide. It is available in examples and then go to firmata and find standard firmata.open this file in Arduino ide and deploy this code into Arduino board.

•	Now setup the formation for traffic light system as shown in the following images and deploy it and run then you can see the LED’s blinking on the bread board system.

•	You can see the interface of led connections and nodes formation in the following images.

![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/ICP-6/Documentation/Image%201.jpeg)

![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/ICP-6/Documentation/Image%202.jpeg)

![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/ICP-6/Documentation/Image%203.jpeg)

![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/ICP-6/Documentation/Image%204.jpeg)

![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/ICP-6/Documentation/Image%205.jpeg)

![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/ICP-6/Documentation/Image%206.jpeg)

![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/ICP-6/Documentation/Image%207.jpeg)

![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/ICP-6/Documentation/Image%208.jpeg)

![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/ICP-6/Documentation/Image%209.jpeg)

![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/ICP-6/Documentation/Image%2010.jpeg)

![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/ICP-6/Documentation/Image%2011.jpeg)



# Conclusion:

In this ICP we learned how to create our own nodes and how to integrate Arduino nodes into node red and how to do traffic light system using Arduino and node red.

# Team members: 

1.	Keesari Shravyala
2.	Karishma Yallanki
3.	Rajashekar Vemula
4.	Sarath Krishna

# Github Links:

Keesari Shravyala:  https://github.com/Shravyala/IOT-Robotic-Programming
Karishma Yallanki:  https://github.com/karishma78/Iot-robotic-programming
Rajashekar Vemula: https://github.com/vemula1802/IOT-Robotic-Programming
Sarath Krishna:    https://github.com/sm3mb/IOT

# You tube link: 

https://youtu.be/C60bit7GVEU

