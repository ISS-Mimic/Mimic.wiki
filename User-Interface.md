# GUI
The Mimic Graphical User Interface (GUI) is ideally the only interaction the user will need to employ to control the model and transmit the telemetry. GUI.py is the main program for the ISS Mimic Project. Run it on the Pi by changing to the Mimic directory and using the command: `python GUI.py` or by double clicking the Mimic Icon on the desktop.

## Mimic Program Main Screen

![Mimic Program Main Screen](http://i.imgur.com/d8vNq9o.png)

This is the main screen for the Mimic Program. There are five buttons: Fake Orbit, Control, Calibrate, Mimic, and Exit. The Mimic button is intentionally disabled until calibration is completed.


## Fake Orbit
![Fake Orbit Screen](http://i.imgur.com/qjiZ6Xh.png)

Fake Orbit allows you to send non-live data to the ISS model to simulate an orbit, other than the live data.

## Control
![Manual Control Screen](http://i.imgur.com/xw4r8mL.png)

Control allows you to manually control each rotary joint on the ISS model. 

Calibrate takes you to a screen that has options to automatically "zero" all the angles on the ISS model. This is important to let the motors know where everything is positioned at startup. The button will rotate all the non-position tracking ISS joints until sensors detect they are at the angles needed for startup. This step must be performed in order to unlock the Mimic screen.
Mimic (once unlocked by completing calibration) takes you to a screen that displays the live ISS telemetry (if available) and provides the buttons to control sending the data to the ISS model. If the send data button has been clicked, but no live data is available, the fake telemetry propagation subroutine will take over until live data resumes. 