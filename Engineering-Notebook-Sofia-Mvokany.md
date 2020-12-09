Engineering logbook 

-	09/08/2020: Created the initial product backlog and was chosen Scrum Master for the RF team 1 DOA team 
-       09/14/2020: Submitted first purchase order with the RTL-SDR dongle, diverse antennas to test, a full kit of motors, Arduino board, Telemetry radios, 
-	09/24/2020: organized a meeting with the team to exchange the purchased supplies and split the project into three big groups: 
•	Sofia and Cassandra work with the SDR and the telemetry radios: The goal is to have the transmitter and receiver communicate and be able to see the spectrum using the SDR
•	Kyle is doing research on how to design, simulate the loop antenna for our prototype 
•	Krishna and Robert work with the stepper motors and the Arduino, to make the rotating platform for our antenna. 
-	 09/28/2020: Group Krishna and Robert as well as Kyle realized that they needed more supplies, so I submitted a new purchase request for a power supply and a diamond antenna. Installed the SDR software package on my computer and started playing around with it: No readings so far. 
-	10/02/2020: 
Got a spectrum reading with one of the antennas that we ordered in our first purchase request. Was able to see a clear peak on the radio spectrum for the radio station WIKD at 102.5 FM. 
-   10/05/2020: 
Cassandra and I attempted to connect the telemetry radios together but we realized that the kit we had did not provide two USB cables so we could not connect them to each other. The transmitter shows that it is actively seeking another radio to connect to. 
Met with the team to work on the Sprint backlog, test plan
-	10/06/2020:
 Cassandra and I were able to get the telemetry radios to connect to each other, but there is no data transfer according to the spectrum shown through the diamond antenna hooked up to the SDR. The LEDs on the telemetry radios show that the radios are connected but there is no data to transfer. 
-	10/14/2020: 
Met with Justin as a group to get more guidance on how to get the radios to communicate. He suggested using the signal generator in the WiDE lab. 
- 10/16/2020: 
We discussed this possibility of using Signal generator with our customer and he rather have us use a pix hawk for the data transfer, did research on pix hawk and how to use it for data transfer inside of a telemetry radio. 

- 10/22/2020: Send out pix hawk suggestions to customer Dr Butka and waiting for purchase. 
Set up team meeting on 10/20/2020 to discuss nect steps and need for support from other members while I am waiting for the new pieces. 
Meeting with Dr Butka and we discussed buying a GPS to connect onto the Pix hawk. Exploring the possibility of creating a bandwidth filter at 915 MHz to isolate our signal. 
- 10/26/2020 : 
I met with Dr Butka to get a spare Pix hawk he had into his office to start playing with it a bit.
Met with Cassandra to get the telemetry radios and start looking at the different pieces needed to connect the radios with each other. Software that we will use to track our Pix Hawk : Mission Planner. 
Downloaded Mission Planner but having a hard time opening it on my computer. 
-10/27/2020: Connected the Pix Hawk to the transmitting radio. Connected the receiving radio to laptop. Radios are blinking red : data is being transfered. 
- 10/28/2020 :
 Filled up a new purchase request with a GPS, a new Pix hawk, SMA cables and a cable stripping tool. 
Worked on the Powerpoint presentation for the Sprint Demo 
Worked with the set up ( telemetry radios, Pix hawk, SDR and diamond antenna) to get data spectrum. It seems like the more time I let the radios communicate with each other, the better the spectrum becomes. 
-10/29/2020: 
Continued refining the PowerPoint presentation on Google slides and added videos and pictures of the set up from yesterday. 
Still working with the same set up to understand the spectrum. Data only seen at 915 MHz and around it but, it seems like the spectrum is different compared to the one I had yesterday. Realized that depending on which telemetry radio is on first, teh data transfer is different. Still trying to figure out what factor affects the spectrum. 
Met with Dr Butka for updates after the end of Sprint 2. Waiting for purchase order to come. 
-11/3/2020: 
Mission planner is not working on my computer, so I have to uninstall and reinstall. Working with Cassandra to figure out how to launch the software since it keeps crashing on my end. 
-11/5/2020: 
Connected the pixhawk to Missplanner and able to record the flight parameters of the pixhawk(the groundspeed, altitude, yaw, vertical speed). 
-11/10/2020: 
Mission planner failed on my computer so I had to uninstall and reinstall it. 
Watching tutorials on how to navigate Mission planner 
Watching tutorials on how to analyze and collect data from Airspy 
-11/11/2020: 
- Airspy: Using the RTL-SDR and the diamond antenna. 
 Out of town so used a radio station around me to analyze signals. Using Airspy, I was able to find a radio station, listen to the picked up signal using the WFM function. I was able to widthen and tighten the bandwidth of the signal, offset and range the signals to see what channels exactly are occupied by the signal. I am able to see clearly what frequencies the data occupies and what the data holds. 
11/16/2020: 
Met in person with the team to assemble the prototype. Printed platform, loop antenna and stepper motor. 
Connected the pix hawk and the telemetry radios. We are able to track the Pix hawk flight pattern when connected to a different computer.
We tested  the loop antenna using the SDR and the frequency hops around a lot. The signal is captured but is much weaker than we expected. We can see a consistent train of data being exchanged at 918 MHz when both radios are on. While rotating the antenna, the frequencies read between -53 dB and -60 dB. The highest measure (-53dB) seems to be registered around when the antenna is aligned with the telemetry radios but we are going to make some more testing to confirm this hypothesis.  
11/19/2020: 
- Run the data transfer experiment outside with Cassandra and was able to have an accurate geographical location for our pix hawk.
- Doing research on how to disable the frequency hopping on Airspy. 

11/24/2020: 
-Research on decoding the Airspy audio files and data spectrum. Can use DSD+ to get a real time export of the data being listened to through Airspy. 
-12/2/2020: Met with team mates to film the prototype and discuss the final demo in details. Still not able to get DSD+ to run on my computer. 
12/08/2020: Worked on the presentation 

