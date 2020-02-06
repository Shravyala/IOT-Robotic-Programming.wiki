Heartbeat Monitoring using Arduino and ThingSpeak

In ICP-2, we have developed a heartbeat monitoring module using Arduino and ThingSpeak.

Components/ Hardware Required:
1.	Arduino UNO board
2.	Wi-Fi Module (ESP8266)
3.	Pulse Sensor
4.	LCD Display (16x2)
5.	2 LED’s (Red, Blue)
6.	2 different resistors (1K and 2K ohms)
7.	3 reset buttons
8.	Connecting wires
9.	Breadboard (for circuit connection)
10.	Connector (to connect from Arduino board to PC)
11.	PC installed with Arduino Software

Circuit Diagram:

 ![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/ICP-2/Documentation/Wiki%20Images/Circuit%20Diagram.png)

Below are the steps involved for circuit connection:
LCD connection:
1.	Connect Vcc pin of LCD to Arduino 5V pin
2.	Connect GND pin of LCD to Arduino GND pin
3.	Connect SDA pin of LCD to Arduino A4 pin
4.	Connect SLC pin of LCD to Arduino A5 pin.
LCD is used to display the pulse readings on the screen.

Pulse Sensor Connection:

![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/ICP-2/Documentation/Wiki%20Images/Pulse%20Sensor.png)

 
Pulse sensor has 3 wires (violet, red, black)
1.	Violet wire is connected to the A0 pin of Arduino
2.	Red wire is connected to 5V power supply of Arduino 
3.	Black wire is connected to GND pin of Arduino
Pulse sensor is used to sense the pulse of the person when touched with fingertip at the front side and displays the pulse rate (BPM) on the LCD.

ESP8266_Wifi Module Connection: 

![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/ICP-2/Documentation/Wiki%20Images/Wi-Fi%20Module.png)

 
1.	Connect the GND pin of Wi-Fi module to the circuit ground using connecting wires
2.	Tx pin of Wi-Fi module is connected to 9th pin of Arduino.
3.	EN and GPIO 3 are together connected to the 3.3 V pin of Arduino.
4.	Rx pin is connected to one end of resistor 1K which is on the bread board. The other end of resistor is connected to 10th pin of Arduino board.
5.	Resistor 2K is connected in series with resistor 1K, and the other end is connected to GND of breadboard using connecting wires.
The ESP8266 module is used to provide internet connection. This module can be used to create hotspot and connect to Wi-Fi network which can easily fetch data and upload it to the ThingSpeak. It can collect data from internet connect using the IP address and API key. In this project Wi-Fi named “sarath” is used and hotspot is created.

ThingSpeak Set up:

ThingSpeak is very useful tool for IoT based projects. By using ThingSpeak site, we can monitor our data and control our system over the Internet, using the Channels and webpages provided by ThingSpeak. ThingSpeak ‘Collects’ the data from the sensors, ‘Analyze and visualize’ the data and ‘Acts’ by triggering a reaction. 

•	Account created with the name Karishma

•	Created a Public channel in it (IP address used "184.106.153.149")

•	Named the fields

•	The API key and use it in code is “3WCZE71UY6N949X6”

Using Android App
The above data can also be visualised using any browser. 

•	ThingSpeak app is downloaded from plays tore and installed in android device.

•	On the app, insert channel ID number and click add. You'll find the ID on your ThingSpeak channel configuration

•	The current values of each variable will be displayed in a graph.


Working:

After defining the inputs and outputs in the source code, program is compiled in Arduino software. After successful compilation the code is uploaded into the Arduino board using the USB connected to PC. First the LCD is switched on and displays the BPM value by touching the pulse sensor. Then after it gets connected to the configured Wi-Fi to display the same values in the ThingSpeak channel in the form of Line graph. Additionally, LCD’s and reset buttons are connected to the Arduino board pins and defined the inputs and outputs in the program code. Whenever the BPM value falls below 100, Blue LED will blink to indicate the drop. In the same way if the BPM is higher than 170, RED LED will blink to the raise in the BPM. 
In order to clear the LCD display, press the first reset button on the breadboard, LCD gets cleared and doesn’t show any value. Press the second button to turn the display completely. Similarly press the third button to switch on the LCD and immediately the value is displayed on the LCD. The variations in the BPM is value is displayed in the ThingSpeak channel with graph. Same thing can be recorded in app viewer too.

 ![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/ICP-2/Documentation/Wiki%20Images/Graph_ICP2.PNG)

![](https://github.com/Shravyala/IOT-Robotic-Programming/blob/master/ICP-2/Documentation/Wiki%20Images/App%20viewer_graph.png)


Team Members:
1.	Keesari Shravyala
2.	Karishma Yallanki
3.	Rajashekar Reddy Vemula
4.	Sarath Krishna

Github Links:

•	Keesari Shravyala - https://github.com/Shravyala/IOT-Robotic-Programming

•	Karishma Yallanki - https://github.com/karishma78/Iot-robotic-programming

•	Rajashekar Reddy Vemula - https://github.com/vemula1802/IOT-Robotic-Programming

•	Sarath Krishna - https://github.com/sm3mb/IOT

Video Link: https://youtu.be/siWOrpzQcX4



