02/02/21'

 Sprint #1 kicked in. We scheduled a weekly meeting with our customer on Tuesdays at 4PM and a weekly team meeting for Thursdays at 5:30PM.
Notes from stand-up meeting with Dr Liu:
- Develop Product Backlog and vision 
-figure out how to track the signal 
-reduce frequency hoping

Notes from meeting with Customer: 
-Characterize the directional properties of the antenna (possibility that we might have to switch to a different type of antenna or shield this current one) 
-Study the software defined radio and figure out how to narrow the frequency hopping range 
- Find a way to output the collected visual data from Airspy to tangible numbers to identify at what time the signal is the strongest/weakest depending on our approach 
- Connect the SDR and the Arduino to work in tandem (collect time, signal and angle). 
02/04/21
Meeting with the team to discuss what to do next. We decided that we will focus on doing research this weekend. Abigail and Sofia on FHSS(frequency-hopping spread spectrum), Cassandra on computing platforms. 
Sabrina and Kyle will be working on the characterization of the antenna. 

02/08/21
Research:
- Radios operate at 915 MHz, therefore they hope around the 33 cm band 902 MHz - 928 MHz, therefore, to be able to extract the hopping pattern, we can try to decode sections of the frequency band in real time. There are a few options of softwares that I am currently exploring, researching: WSJT-x, DSD+ and FMPA.

02/09/21
Exploring WSJT-x software: 
To work with WSJT-x, I need to connect this software to a port, Airspy to another one and match the ports so that they can output the same data.
After further investigation and the standup meeting, it seems like the hopping pattern will be too complicated to decode, therefore we need to find a different way to extract the data from graphical to frequencies and dB loss. 
-Explore the idea of DSSS radios ? 

2/11/21
Worked on breaking down the big tasks incorportated in our sprint backlog and the SRS initial release. 
2/16/21
Research: 
Telemetry radios: 
Using mission planner, we can extract graph of the signal strength that both radios are emitting and diagnose the range problem. The RSSI (received signal strength indication) from the local radio and the remrssi is from the remote radio. These values are related to the signals's dBm using the following approximation's equation: 
signal_dBm = (RSSI*1.9) - 127

This graph will help us determine the amount of signals and noise received on the ground and the aircraft at any time when the connection is active. 
We can calculate it as the highest given point on the receiving radio. 

Source: https://ardupilot.org/copter/docs/common-3dr-radio-advanced-configuration-and-technical-information.html

Signal decoder softwares: 
So far, the softwares I have found were not working on the signal band I desired and I was not able to shift it as they seem to be designed for FT8 signals (1.84 MHz - 144 Mhz). I am doing research on UHF signals (33 cm band signals), and softwares used to extract the collect the time and dB loss from the visual graph. 
- Got a virtual audio cable to connect SDR sharp (Airspy) and DSD plus through the command prompt. 

- Picked up the radios from Abigail, after she changed the number of channels between which the signal could hop to 1, we set a maximum frequency and a minimum frequency. We were able to shift the hop and we can now see, the signal clearly focused between 914.75 and 915.5 MHz. 

2/17/21 
- worked on the SDD with the group
- gave the diamond antenna that I have been using to receive the signals with the SDR to Kyle for testing and characterization in the anechoic chamber.

2/18/21
 - meeting with the group. We started discussing the next steps. I will continue doing research on the computing platforms and the yagi antenna. 


2/23/21
- Started to get the Sprint demo presentation ready. 
Research on Yagi antenna: 
https://www.electronics-notes.com/articles/ypo-propagation/yagi-uda-antenna-aerial/theory.php
https://www.elprocus.com/design-of-yagi-uda-antenna/ 
I am using the Hunt library search engine to find more material. 

I am currently compiling a list of potential Yagi antennas to order for testing, that I will discuss with Dr Butka during out customer's meeting. 

2/25/21 
- Visited the library and got some books on modern antenna theory to further understand the theory and design behind Yagi antennas 
- Worked on the Sprint demo presentation 

3/1/21
- Downloaded GNU Radio to explore it as a computing platform for the SDR data 
- Contacted Krishna for some help and guidance on how she extracted the data from GNU for the RFR team. 
Antenna theory research: Yagi antenna 
Book: Antennas and radiowave propagation
Notes: 
 Chap 3: 3.9 Parasitic antennas 
Parasite antennas = not all the elements are driven. ex: Yagi-Uda array. 
Issue with developing parasitic antennas: difficulty in calculating the mutual impedances, electrical lengths and optimal spacing. (integrated in complex non linear ways)

A simple parasitic array will consist of a reflector and a driven element. This is a two-element array. 
reflector - non driven element - its voltage is 0 and we can say 0 =Z11.I1 + Z12.I2 and V2 = Z12.I1 + Z22.I2

We can solve and find the currents I1 and I2. 
I1 = -Z12.V2/Z11.Z22 -(Z12)^2 and I2 = Z11.V2/Z111.Z22 - (Z12)^2

From the ratio I1/I2, we have the array factor. (Refer to (3.94)) 
You obtain maximum radiation when the angle relative to the array phi=0. 
In practice, the reflector's electrical length must be greater than the resonant's length and the spacing d should be around 0.15*lambda0. 
Ideally, d = lamda0/4, alpha*d = -pi/2 and |Z12/Z11|=1 . With this value of d, Z12 is small i.e small induced current. So d smaller is better. 
When parasitic element shorter than resonant's length, it acts like a director and maximum radiation occurs in its direction. Optimized results happen when using both reflector and director parasitic elements --> Yagi array. 

Shortcoming: small radiation resistance at the driven element and bandwidth only 2 to 3% because of critical tuning of parasitic elements. (narrow band antenna) 
Typical Yagi antenna: end-fire array with one driven element, one reflector and several director elements. 
All terminal voltages are 0 in the elements. The -1 element is the reflector, 0 the driven element and 1,2,...n the director elements.(Check equations 3.95)

If we know all of the mutual impedances, we can calcutate the induced current and the radiating field. This design requires that we choose appropriate spacing d, between the elements, and electrical lengths l to obtain current of the appropriate phase and get in-phase radiated field in the forward direction. 

3/2/21 
- Set up a meeting with Krishna and Abigail to discuss how to work with GNU radio and/or Simulink as our computing platform 
- Downloaded GNU radio on my computer but it seems to flag it as a virus, therefore Abigail was tasked to download it and start it on her computer. We will work together on that. 
- Send out purchase request to Dr Butka 
- Met with Krishna and Abigail and discussed the future of our computing platforms. We will be using Simulink to simulate the wave and compare it to the SDr generated wave. Abigail and I will meet on Friday to start running the simulation. 

3/4/21
- Updated the Sprint backlog and the SRS V2 software interface. 

3/5/21
- met with the team and decided that we will test the Yagi antenna at 3:30pm on Monday 
- met with Abigail to test Simulink. We were able to run the test but we got the result from Simulink with dbm vs frequency while Airspy gives us dbFS vs frequency. We are getting very similar displays around our center frequency but not quite the same. We are not sure of what is happening and we need to check with Dr Butka and see if he could help her find out what is the conversion rate and why our display is different than the Airspy one. 
- picked up the commercial yagi antennas from Dr Butka. Missing the adapter for two of those. But one of the antennas has the proper SMA connector. We will test this one in the anechoic chamber. 

3/8/21
- We were not able to get into the lab and use the anechoic chamber due to capacity restriction in the WIDE lab. We rescheduled the test for tomorrow after 5pm. 

3/9/21

- met with Abigail and worked on the reading the RTL-SDR received signal using Simulink. We were able to identify the signal at 917.25 MHz. 
- run ADS simulation for Sabrina 
- went to the WIDE lab to see if we could mount the antenna in the anechoic chamber. Based on the current set up, we were not able to mount it but we have two ways that might work. One will be to disconnect the pipe and screw the yagi antenna directly on top of port. It might not be fully centered but we can try or, our second option would be to design a grip to 3D print and hold the antenna in place around the center pipe. 

3/11/21
- updated Test plan 
- sent out an email to Justin to schedule a time for me to test the yagi antenna in the anechoic chamber. 

3/12/21
- tested the commercial yagi antenna in the anechoic chamber with Kyle. Our set up was very artisanal but we made it work. (Kyle has the visuals from the test) 
- The antenna is showing good gain at 90 degrees, showing directionality. We will have to run the test again to confirm this. We need to do it under direct supervision from Justin from now on, to make sure we execute it properly. 

3/18/21 

- edited the SRS 

3/19/21
- In isolation. Reached out to Dr Butka to coordinate Kyle picking up the supplies for the coaxial loop antenna.

3/23/21

- I have been in isolation since Thursday after testing positive for COVID-19 so it has been hard for me to participate in in-person testing for our project. 
- Discussed with my teammates the research I can perform remotely to help support them in what they are doing in person currently. I will be doing research on PCB loop or dipole antennas for Sabrina, to help shift the frequency band used and will start working on the presentation for Thursday. 

3/30/21

- Out of isolation. Updated the code issues and sprint backlog for this last sprint. 

4/1/21
- Met with Cassandra and Abigail to test the telemetry radios outside in the courtyard to avoid signal bouncing off the walls of buildings. With the telemetry radios plugged into one laptop and the SDR on another one, we rotated the diamond antenna to face 90 degrees and 0 degrees from the radios. We were able to identify the signal properly but there is not much difference in the directionality. 
- took the SDR and telemetry radios from Abigail to recreate this test with the Yagi antenna tomorrow. 

4/2/21
- went to the wide lab to meet Justin who showed me how to operate the 3D printer
- printed the platform but it didnt fit the stepper motor. I dont have SolidWorks on my computer so I have to wait for Kyle to send me the updated platform with the new dimensions 
- tested the yagi antenna with the SDR. We will need an extension cord because the SMA cable on the antenna is too stiff. The Yagi antenna has a much better gain than the diamond antenna, we can see nicely where the signal is exchanged. 

4/7/21
- went in the WIDE lab to print out the platform. The bed was not leveled so it would not stick. I tried to calibrate it but there was no manual on how to do it precisely as it uses nodes that arent labeled. I played around with it for a while but could not get the bed to a point where it was printing properly. It looks leveled, but still scratches on one side.

4/8/21
- printed the platform for the stepper motor. 

4/13/21
- met with the team to integrate the system 
- integrated the 3D printed platform with the stepper motor. 
- screwed the antenna on the platform as well.

4/18/21
- met with the team in the wide lab for the system integration. We stuck the stepper motor and Arduino to a piece of wood to keep the whole system together. 
- tested the rotation of the system
- tested the Yagi antenna directionality and how well it received the signal depending on the angle of the antenna. We were able to observe a change when the antenna was fully facing away compared to towards the telemetry radios and we can see the signal decreasing while the angle changes as well. 
- discussed the idea of shifting the code to Matlab as Simulink is hard to work with to output the position at which the signal was the strongest for our DOA. 

4/20/21
- updated the test plan

4/22/21 
- worked on the IEEE presentation 
- met the team for further testing 

4/27/21
- met with the team for the final test and adjustments. Full system integration and shoot of the final demo video. 
- worked on the final sprint demo presentation 

