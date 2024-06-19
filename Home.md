Welcome to a journey into the world of WiFi Wizardry with NodeMCU! This blog post introduces readers to the exciting realm of Internet of Things (IoT), using both ESP8266 WiFi library and WebServer library as examples. By the end of this tutorial, you'll have a clear understanding of how to create a simple web server on a NodeMCU board. This will enable you to control devices or obtain data over a local network.

# **Getting Started**

> * **NodeMCU Board:** NodeMCU is a low-cost open-source IoT platform based on the ESP8266 WiFi module. It's perfect for prototyping IoT projects due to its built-in WiFi capabilities and GPIO pins for connecting sensors and actuators.

![image](https://github.com/Redfox-Secuirty/WiFi-Wizardry-with-NodeMCU/assets/173128884/4c743497-4c74-406d-aaa1-b4acbd36b667)

> * **Arduino IDE:** We will use the Arduino IDE to write, compile and upload code onto the NodeMCU board. Make sure you have it installed on your computer.

![image](https://github.com/Redfox-Secuirty/WiFi-Wizardry-with-NodeMCU/assets/173128884/5dd71986-396d-4dfe-abdf-43c168e79813)

> * **ESP8266WiFi and ESP8266WebServer Libraries:** These libraries provide the necessary functions and classes to establish WiFi connections and create a web server on the NodeMCU board.

Diving into the procedure

Before entering the code to turn your NodeMCU into a WiFi hotspot, you need to ensure that you have set up your Arduino IDE and NodeMCU board correctly. Here are the steps you should follow:

> * **Install Arduino IDE:** If you haven't installed the Arduino IDE already on your computer, download and install it from the official Arduino website: Arduino Software. https://www.arduino.cc/en/software

> * **Install ESP8266 Board:** Since NodeMCU is based on the ESP8266 chip, you need to install the ESP8266 board package in the Arduino IDE. Launch the Arduino IDE, navigate to File > Preferences and paste this URL in the "Additional Board Manager URLs" field:  http://arduino.esp8266.com/stable/package_esp8266com_index.json 
Then, go to **Tools > Board > Board Manager**, search for "esp8266" and install the board package.

> * **Select NodeMCU Board:** After installing the ESP8266 board package, select the NodeMCU board from **Tools > Board > NodeMCU 1.0 (ESP-12E Module)**.

> * **Set Port:** Connect your NodeMCU board to your computer using a USB cable. Go to **Tools > Port** and select the port to which your NodeMCU is connected.

> * **Install Required Libraries (Optional):** The code provided doesn't require any additional libraries. However, if you plan to use any specific libraries in your project, you'll need to install them via **Sketch > Include Library > Manage Libraries**.

Once you've completed these setup steps, you're ready to enter the code provided in the previous response into the Arduino IDE, customize the SSID and password according to your requirements, and upload it to your NodeMCU board.

## **The Code** 

Let's look at the code snippet provided:

![image](https://github.com/Redfox-Secuirty/WiFi-Wizardry-with-NodeMCU/assets/173128884/6e0d1f92-d962-466e-aead-86a386dae4f3)

**Understanding the Code**

Let's break down what each part of the code does:

> * **Library Inclusions:** We include the necessary libraries for WiFi connectivity and web server functionality.

**> * WiFi Configuration:** You need to specify the SSID and password of your WiFi network. The NodeMCU board is configured to act as an access point (AP) using the WiFi.softAP() function.

> * **Server Initialization:** We create an instance of the ESP8266WebServer class on port 

> * **Setup Function:** In the setup () function, we initialize serial communication, connect to WiFi, start the web server, and print the IP address of the NodeMCU.

> * **Loop Function:** The loop () function continuously handles incoming client requests and prints the number of connected devices every 5 seconds.

**Serial Monitor:**
![image](https://github.com/Redfox-Secuirty/WiFi-Wizardry-with-NodeMCU/assets/173128884/e1bb2e1f-a140-4baf-a699-adcee51d9213)

**Output:**
![image](https://github.com/Redfox-Secuirty/WiFi-Wizardry-with-NodeMCU/assets/173128884/80268a9c-eae9-4b22-b5b2-436593beeccc)

### **TL;DR**

With just a few lines of code, you've unlocked the power of WiFi communication and web server creation with NodeMCU. This is just the beginning of your IoT journey! Experiment with adding sensors, controlling actuators, or integrating with other web services to create truly magical WiFi-enabled projects.
Stay tuned for more WiFi Wizardry adventures! 

Happy tinkering!





