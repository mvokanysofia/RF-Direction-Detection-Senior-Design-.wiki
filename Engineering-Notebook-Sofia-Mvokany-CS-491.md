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





