# GUI
The Mimic Graphical User Interface (GUI) is ideally the only interaction the user will need to employ to control the model and transmit the telemetry. GUI.py is the main program for the ISS Mimic Project. Run it on the Pi by changing to the Mimic directory and using the command: `python3 GUI.py` or by double clicking the Mimic Icon on the desktop.

The program is intended to provide useful insights into the ISS activities, even without the physical model. 

## Mimic Program Main Screen

![Mimic Program Main Screen](https://github.com/ISS-Mimic/Mimic/blob/master/Pi/ProgramImages/2019-12-01-201551_800x480_scrot.png)

This is the main screen for the Mimic Program. There are five buttons: Control, Mimic, Settings, Simulate Orbit, and Exit.

## Simulate Orbit
![Simulate Orbit Screen](http://i.imgur.com/qjiZ6Xh.png)

Fake Orbit allows you to send non-live data to the ISS model to simulate an orbit, other than the live data.

## Control
![Manual Control Screen](https://github.com/ISS-Mimic/Mimic/blob/master/Pi/ProgramImages/2019-12-01-201602_800x480_scrot.png)

Control allows you to manually control each rotary joint on the ISS model. 

Mimic (once unlocked by completing calibration) takes you to a screen that displays the live ISS telemetry (if available) and provides the buttons to control sending the data to the ISS model. If the send data button has been clicked, but no live data is available, the fake telemetry propagation subroutine will take over until live data resumes. 

![Mimic Screen](https://github.com/ISS-Mimic/Mimic/blob/master/Pi/ProgramImages/2019-12-01-201622_800x480_scrot.png)

![EPS Screen](https://github.com/ISS-Mimic/Mimic/blob/master/Pi/ProgramImages/2019-12-01-201643_800x480_scrot.png)

![Orbit Screen](https://github.com/ISS-Mimic/Mimic/blob/master/Pi/ProgramImages/2019-12-01-201627_800x480_scrot.png)