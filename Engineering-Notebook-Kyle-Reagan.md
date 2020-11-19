9/17-9/23 (Sprint 1 Week 2)
* Did research into basic principles of antenna theory.
* Did research on loop antenna theory.

9/24-10/1 (Sprint 1 Week 3)
* Tried to run calculations on required loop antenna size for 915 MHz.
* Determined size was very small, about 3 cm diameter. Needed to discuss with customer.
* Customer provided link to loop antenna that operates at 915 MHz.

10/2-10/8 (Sprint 1 Week 4)
* Did sprint demo.
* Researched how to do antenna simulations using Ansys HFSS software.
* Ran into problem trying to run simulations, possibly due to new version of software being released.
* Emailed Dr. Rojas to try and get installation link for new version of Ansys HFSS.

10/9-10/15 (Sprint 2 Week 1)
* Still no response from Dr. Rojas.
* Used Keysight ADS to design bandpass filter centered around 915 MHz.
* Tried looking into alternative antenna simulation software.

10/16-10/22 (Sprint 2 Week 2)
* Emailed Dr. Rojas again with no luck.
* Justin sent me install files for another version of HFSS.
* Simulations still not working. Error with MPI library.
* Unsuccessfully tried troubleshooting HFSS.

10/23-10/29 (Sprint 2 Week 3)
* Standup meeting with Dr. Liu
* Finally found out issue with HFSS is port error.
* Disabling firewall and antivirus still doesn't fix issue.
* Begin research into Mission Planner software
* Dr. Rojas sent me videos covering antenna basics as well as the install files for new version of HFSS.
* Still run into previous issue. Will have to get access to RF lab to run simulations.
* Sprint 2 demo

10/30-11/5 (Sprint 3 Week 1)
* Reviewed testing procedure to determine range measurement
* Waiting to pick up cable from Dr. Butka
* Ordered tools to create antenna

11/6-11/12 (Sprint 3 Week 2)
* Received coax cable from Dr. Butka as well as tools to make antenna
* Not the coax cable we had intended. Inner conductor (intended for the antenna) is comprised of twisted wires instead of solid wire.
* Received capacitors for impedance matching in antenna.
* Placed order for solid copper cable to make antenna.
* Cable came in. Made 2 prototype loop antennas (.1 lambda and .2 lambda), and they both appear to work. Still needs to be tested with pixhawk device.
* SDR now has issue connecting to computer (device not recognized)
* Troubleshooting included uninstalling and _attempting_ to reinstall driver which failed, trying on different USB ports, and trying on another PC.
None work, indicating very likely hardware issue with the dongle.
* Placed order for new SDR.

11/13-11/19 (Sprint 3 Week 3)
* SDR and coax cables for new antenna arrived
* Used AutoCAD to construct a platform for connecting the motor to the antenna
* Connecting coax cable to bare wire antenna produced a non-functioning antenna
* Simple wire connected to antenna worked. Picks up FM radio frequencies and gain changes with direction
* 3D printed platform was slightly too small (possibly due to printer resolution)
* Antenna taped to platform to rotate with motor
* Demo with Dr. Butka
* Picks up Pixhawk signal intermittently with issues due to frequency hopping
* Developed a new antenna for 918 MHz
