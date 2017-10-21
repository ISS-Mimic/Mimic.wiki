# The Mimic Project:
The project consists of three main efforts:

## The ISS Physical Model
A main goal of this project is developing open, publicly available, CAD files in order to 3D print a 1/100 scale ISS model. The CAD files will be optimized for printing and structural integrity and altered for adding motors, lights, and sensors inside the model. The motors will be used to rotate the components that actually rotate on the real ISS. The lights are mostly just for show and cool info features that interface with the mimic program. The goal is to construct the ISS 3D printed model, install the motors, and develop instructions that will allow anyone with a suitable 3D printer to replicate the process.

## Arduino System
The Arduino system will receive telemetry passed on by the Raspberry Pi. The Arduino then provides the necessary control logic to drive the physical model motors and match the model ISS joint angles with the real ISS joint angles.

## Raspberry Pi
The Raspberry Pi contains the javascript code (ISS_Telemetry.js) to subscribe to the ISS telemetry server and store that data in an SQLite database (iss_telemetry.db). The Pi also runs the python program (GUI.py) that reads the data from the SQLite database and transmits it to the Arduino, while also displaying the telemetry in a condensed, informative manner to the user. GUI.py also presents a lot of general ISS information concerning current operations and hardware. 