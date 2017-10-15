# Telemetry

Data transmitted from the space station (sensor values, commands, other information...) and received on the ground is called telemetry. The purpose of the Mimic program is receiving the publicly accessible telemetry from the ISS and presenting it in an informative manner and transmitting some of it to an arduino to run motors and match the physical orientation of the moving ISS joints. 

# Telemetry Signal Status
## Signal Acquired aka AOS (Acquisition of Signal)
(insert picture of the signal acquired icon)
The "Signal Acquired" status indicator means that the program has a live connection with the NASA mission control public data adapters transmitting the actual data from the ISS. 

## Signal Lost aka LOS (Loss of Signal)
(insert icon)
The ISS transmits telemetry by pointing a moving antenna dish at a Tracking and Data Relay Satellite (TDRS - pronounced Tee-Dress) which then relay the data to a ground station which forwards the data to NASA. There are three groups of TDRS satellites, that are in geostationary orbits over the Indian Ocean (TDRS-Z), Pacific Ocean (TDRS-West), and Atlantic Ocean (TDRS-East). The three TDRS groups have overlapping coverage area so there can be continuous data transmission from spacecraft (ideally). However, usually the TDRS-Z group is only utilized during critical operations (spacecraft docking to the ISS or during a spacewalk...), so during normal operations the ISS will always lose signal over the Indian Ocean (known as the Zone of Exclusion (ZOE)). Even with all three TDRS groups operating, the ISS will always lose signal during a "handover". While the ISS travels along it's orbit, it passes under the TDRS satellites which remain stationary over the same point on Earth, so once the ISS is getting close to the end of one TDRS group's coverage, the moving antennas will have to stop pointing at one TDRS satellite and will have to swivel all the way to acquire the next TDRS satellite along the ISS orbit. During these swivels (handovers), the antenna will be between satellites and can't transmit information to the ground. 

So in summary, Signal Losses will occur primarily:
     Every time the ISS passes over the Indian Ocean (for up to 15 minutes until the ISS gets into the coverage zone of the TDRS West satellites)

