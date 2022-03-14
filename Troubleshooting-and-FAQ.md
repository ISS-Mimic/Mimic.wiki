# Troubleshooting

## Motors
### BGAs / SARJs aren't turning
* Is the power to the motor controller boards on? - Check that the LED on the motor shield on top of each metro board is on
* Is the motor control signal being sent up the HDMI (or whatever) cable? - Check the one of the two diagnostic LEDs on the HDMI shield is lighting up when you try to send a motor turn command (these illuminate when any voltage is sent to the motors).


## Software

## Telemetry
### Stale Telemetry
* Happens, we can't control this. Sometimes the data goes out.
### Can't connect to the telemetry
* Make sure the raspberry pi clock is correct. If the time not correct this causes security issues and the telemetry server won't connect. Use ``sudo rdate time.nist.gov`` to update the clock from the command line.