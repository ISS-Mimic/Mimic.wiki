# Mimic Program Main Screen

![Mimic Program Main Screen](http://imgur.com/a/SLfPg)

This is the main screen for the Mimic Program. There are five buttons: Fake Orbit, Control, Calibrate, Mimic, and Exit.

Fake Orbit allows you to send non-live data to the ISS model to simulate an orbit, other than the live data.
Control allows you to manually control each rotary joint on the ISS model
Calibrate takes you to a screen that has options to automatically "zero" all the angles on the ISS model. This is important to let the motors know where everything is positioned at startup. The button will rotate all the non-position tracking ISS joints until sensors detect they are at the angles needed for startup. This step must be performed in order to unlock the Mimic screen.
Mimic (once unlocked by completing calibration) takes you to a screen that displays the live ISS telemetry (if available) and provides the buttons to control sending the data to the ISS model. If the send data button has been clicked, but no live data is available, the fake telemetry propagation subroutine will take over until live data resumes. 