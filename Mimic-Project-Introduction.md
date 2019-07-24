# The Mimic Project:
The purpose of the ISS Mimic project is to create a 1% scale 3D-printed model of the International Space Station that uses commonly-available hobbyist electronic equipment to rotate all of the moving joints on the ISS using actual data transmitted from the ISS in real time. Our goal is to enable anyone in the world to watch exactly what the ISS is doing at any time in order to spread public spaceflight awareness and further STEM engagement.

All of the Computer-Aided Design (CAD) models, 3D-printing files, and software is all completely open source, and anyone who wants to modify/improve our original project is free to do so. Our intended audience is anyone in world, but especially libraries, museums, classrooms, or anywhere that could benefit from increased awareness of the work being done in space to improve life on Earth.

The model itself is 3D-printed as much as possible, with small motors embedded in every section that needs to rotate. The ISS has 12 rotating interfaces, most of which are constantly moving to allow the solar arrays to point at the Sun and maximize power production. Popular STEM-friendly Arduino microcontrollers are used to control the motors and a Raspberry Pi computer is used to retrieve the ISS data (telemetry) and provide it to the Arduinos and also display that information in an informative way to the users. The information is designed to be easily understandable by people new to spaceflight but also interesting to existing space enthusiasts.

The ISS Mimic project is a 100% volunteer effort from space enthusiasts who just want to share our interest in human space exploration with the world.

## The ISS Physical Model
A main goal of this project is developing open, publicly available, CAD files in order to 3D print a 1/100 scale ISS model. The CAD files will be optimized for printing and structural integrity and altered for adding motors, lights, and sensors inside the model. The motors will be used to rotate the components that actually rotate on the real ISS. The lights are mostly just for show and cool info features that interface with the mimic program. The goal is to construct the ISS 3D printed model, install the motors, and develop instructions that will allow anyone with a suitable 3D printer to replicate the process.

## Arduino System
The Arduino system will receive telemetry passed over USB by the Raspberry Pi. The Arduino then provides the necessary control logic to drive the physical model motors and match the model ISS joint angles with the real ISS joint angles.

## Raspberry Pi
The Raspberry Pi contains the javascript code (ISS_Telemetry.js) to subscribe to the ISS telemetry server and store that data in an SQLite database (iss_telemetry.db). The Pi also runs the python program (GUI.py) that reads the data from the SQLite database and transmits it to the Arduino, while also displaying the telemetry in a condensed, informative manner to the user. GUI.py also presents a lot of general ISS information concerning current operations and hardware. 