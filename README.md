# Upstartinterns-task-1
Smart Distance Detection System Using ESP32 and Ultrasonic Sensor
Project Description: Smart Distance Detection System Using ESP32 and Ultrasonic Sensor

The Smart Distance Detection System is an embedded systems project developed using an ESP32 microcontroller and an HC-SR04 ultrasonic sensor. The main objective of this project is to measure the distance between the sensor and an object and automatically control an LED based on the measured distance.

The HC-SR04 ultrasonic sensor sends ultrasonic waves and receives the reflected waves from an object. The ESP32 calculates the distance using the time taken by the waves to travel to the object and return.

When an object is detected within a predefined distance of 20 cm, the ESP32 automatically turns ON the LED as an alert indication. When the object moves beyond 20 cm, the LED turns OFF.

The measured distance is also displayed on the Serial Monitor for real-time observation. This project demonstrates the basic concepts of sensor interfacing, microcontroller programming, input/output operations, and automation.

Technologies Used: ESP32, HC-SR04 Ultrasonic Sensor, Arduino IDE, Embedded C/C++, and Wokwi Simulator.

Applications: Smart parking systems, obstacle detection, distance monitoring, and basic automation systems.
