1-28-2021
- Created Engineering Notebook!

***
2-2-2021
- Met with Dr. Butka to discuss semester goals
    - Characterize Antenna
    - Modify radios so they do not frequency hop
    - Create platform to hold antenna and motors properly
    - Connect SDR from Arduino

***
2-3-2021
- Met with team to discuss product vision and PBL
- I am going to be working with Sofia and another Cassandra on the modifying radios to not frequency hop

***
2-4-2021
- Attended class, discussions on revised PBL

***
2-5-2021
- Met in-person with team to see full system in action
- Sofia, Cassandra, and I agreed to split up the 2 radios, one for me and one for Sofia and Cassandra to try to either
    - Get rid of the frequency hopping
    - Minimize the frequency hopping
- Took one of the SIK radios, I have a personal RTL-SDR so we were able to split them up

***
2-6-2021
- Talked with Dr. Butka and came up with a personal plan on how to modify the SIK radios

1. Research documentation on the radios
2. Perform the actual modification to diminish frequency hopping
3. Plug radio and RTL-SDR into laptop, open AirSpy and check the 915 MHz frequency for results
4. If results are good, acquire both radios, modify the second, plug one into laptop, one into Pixhawk, and check AirSpy

***
2-9-2021
- Attended class discussion
- Worked on SRS documents

***
2-11-2021
- Attended class discussion

***
2-16-2021
- Researched SIK radio frequency hopping
     - https://ardupilot.org/copter/docs/common-configuring-a-telemetry-radio-using-mission-planner.html
     - https://ardupilot.org/copter/docs/common-3dr-radio-advanced-configuration-and-technical-information.html
     - To change number of channels the radio uses, modify NUM_CHANNELS to 1
     - To change the number of freq. hop. channels, you need both radios set up and communicating with each other over Mission Planner
     - Once connected, Initial Setup --> Optional Hardware --> 3DR Radios --> Load settings
     - Modify NUM_CHANNELS to 1, --> upload Firmware
- From the second link provided:
     - "The two radios need to work out each others frequency hopping pattern. They do this by slowly changing the receive channel while rapidly 
       changing the transmit channel. This process of getting in sync with the other radio takes just a few seconds at high air data rates . . ."
     - If we can locate/replicate this code it could be possible for us to identify the frequency hopping pattern
- I need to coordinate with Sofia to meet in-person with the "drone" so we can modify NUM_CHANNELS and then check with the SDR to see if there is any difference

- I realized that I can do it w/o Mission Planner
     - Open PuTTY , create new profile, Serial Connection, COM6, Baud 57600, click Open
     - Type "+++" and hit enter very quickly to start command mode, "OK" denotes entering
     - Type "ATI5" to view all modifiable parameters
     - Type "ATS10=1" to set NUM_CHANNELS = 1
     - Type "AT&W" to write change to EEPROM
     - Disconnected the radio 
     - Reconnected the telemetry, reconnected through PuTTY, "ATI5", confirmed that the NUM_CHANNELS param was changed!
