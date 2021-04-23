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
     - https://docs.px4.io/master/en/data_links/sik_radio.html
     - https://diydrones.com/forum/topics/3dr-radios-will-not-connect-for-initial-setup

     - To change number of channels the radio uses, modify NUM_CHANNELS to 1
     - To change the number of freq. hop. channels, you need both radios set up and communicating with each other over Mission Planner
     - Once connected, Initial Setup --> Optional Hardware --> 3DR Radios --> Load settings
     - Modify NUM_CHANNELS to 1, --> upload Firmware


- My initial plan was to modify NUM_CHANNELS using Mission Planner, but I realized that I can do it w/o Mission Planner
     - Open PuTTY , create new profile, Serial Connection, COM6, Baud 57600, click Open
     - Type "+++" and hit enter very quickly to start command mode, "OK" denotes entering
     - Type "ATI5" to view all modifiable parameters
     - Type "ATS10=1" to set NUM_CHANNELS = 1
     - Type "AT&W" to write change to EEPROM
     - Disconnected the radio 
     - Reconnected the telemetry, reconnected through PuTTY, "ATI5", confirmed that the NUM_CHANNELS param was changed!

- Met with Sofia to swap telemetry units, updated Sofia's unit with the NUM_CHANNELS=1
- Lots of signals over Frequencies 914.75-914.25 MHz, they primarily popped up when the radios connected to each other, with peaks that were randomized every time the units connected to each other

- Later on we will test this same setup, but further away, we are right now next to each other
- We know the sdr picks up the signal, now we need direction

***
2-18-2021
- Attended class discussion
- Worked on SDS V1

***
2-19-2021
- In-person meeting with team, discussed how we were to progress
- Main goal is to get sprint demo together, there will be a PowerPoint
- Currently, as previously said in class, I don't have a lot to do until the antenna is chosen and mounted so we can see the SDR# output and determine how to best implement a tracker

***
2-23-2021
- Attended class discussion
     - Start working on figuring out the magnitude of the data!
- Meeting with Dr. Butka
     - Said to utilize MATLAB to look at signal magnitudes

***
2-26-2021
- Worked on Sprint 1 Demo

***
2-25-2021
- Worked on Sprint 1 Demo
- Attended class and presented

***
3-2-2021
- Talked with Sofia about the computing platform, she asked me to help out as she has hit a wall
- Sofia also asked me to download and test out GNU-radio
     - I downloaded GNU-radio and opened up the gnuradio-companion, it is similar to Simulink
- I also looked into alternate computing platforms, namely Simulink as I have prior experience with the RTL-SDR additional packages
     - The code I have brings in RTL-SDR information, you set the center frequency to 25 kHz lower than the intended frequency, and this sets the frequency of choice to 25 kHz
     - This data then goes through a filter, then a complex to magnitude-phase block
          - I believe the output of this complex to magnitude block is what we're looking for

- Met with Sofia and Krishna to learn more about GNU-Radio, Krishna has prior experience with it
- Came to the conclusion that we will give Simulink a shot first
- I will show Sofia the ropes of the software as well as collect data using the SDR on Friday during our in-person team meeting
     - We will use this data for testing/modifying the pre-existing Simulink code to our needs

***
3-9-2021
- Completed task "Read Signal from RTL-SDR in Simulink"
- Completed task "Compare SDRSharp signal to Simulink signal"
- Started task "Edit Simulink diagram to output magnitude and phase angle"
     - Current issues with this - images - the current output of raw/after band-pass do not look appropriate - it is centered/symmetrical around 0
          - This code worked as expected previously with the same outputs, it could just be we are interpreting/outputting things incorrectly
- Met with Sofia, she gave me the telemetry units and SDR/Antenna setup to see what exactly the issue is

***
3-13-2021
- Met with Dr. Butka to work on telemetry radios
- May have bricked one of the radios trying to update parameters through Mission Planner
- Raw data output appears to work better than interpreting the filtered - probably because filtering is AM filtering instead of FM, an oversight on my part

***
3-18-2021
- Worked on SDD

***
3-19-2021
- Met with rest of the team to discuss progress
- Made plans to work with Sofia on the telemtry radios

***
3-20-2021
- Worked with Dr. Butka again on telemetry radios
- Butka bought new telemetry radios as we bricked the previous set - we now know how to reflash the firmware
- set num channels = 1
- set min/max to 915/916
- Used explore_the_spectrum.slx to view the spectrum centered at 915.10, got video showing the directional antenna working
     - The packets are sent intermittently, we want to try modifying the radio to send packets more frequently
- set Error Control on to send more packets 
- Tried modifying baud to be lower, meaning more packets sent, and bricked the radios
- The Mission Planner method of modifying the radios is very convenient, but not well coded. The alternative is doing everything by hand, but it takes absolutely forever to do

***
3-31-2021
- Modified freshly reflashed radios: 
     - min/max freq. 915MHz/916MHz
     - ECC on : doubles amount of data transmitted
     - Num channels - 1
     - Air Speed = 32 : half of default 
     - Baud - realized that baud rate is serial rate, not inter-radio rate.

***
4-1-2021
- Met up with Cassandra and Sofia before class to perform test of modified telemetry radios 
- Goal is to make sure they work and see if they are sending packets frequently enough for our use

- Test was successful - criteria for success: Could we see the modified telemetry units with the SDR set at center frequency of 915MHz
     - Could see signal when both telemetry units were plugged in, could not see a signal when both telemetry units were unplugged
     - Issue: with Diamond antenna, not a lot of difference between pointing at and pointing 90 degrees away from telemetry units
          - Potential Cause: Too close proximity to radios?/Reflections from buildings? 
          - Approx. Dist from radios during testing: 15-20 ft, in middle of campus quad
     - Packet rate - definitely more packets sent than before
          - There was an almost observable time lag in the Simulink code that could have caused the issue
          - We can continue to modify these radios if necessary

***
4-3-2021
- AGC was confirmed to be off
- Changed gain from 25 to 0, and we were able to see a difference as we walked away from the radio, from -10 to -50 dB
- This is likely due to the gain over-saturating the values. There may be a built-in maximum for the dB and it was pushing all other values up to that maximum, so we could not see a difference

***
4-13-2021
- Simulink-Arduino comms has a built in library
- Can simply send data to one of the Arduino's output ports and have the Arduino code repeatedly read the value

- Further work: hook up to an Arduino and blink LED, Perform same test as before, when a certain gain is reached blink an LED, Perform same test as before, when the "highest" gain is reached blink an LED

***
4-14-2021
- Met up with team to work on system integration
- Confirmed Simulink can send the Arduino updates over Serial 
     - Just have to make sure the Arduino doesn't utilize the Serial link, otherwise Simulink cannot send data.
- Assisted in making sure the Arduino could still control the Stepper Motor
- Helped everyone else out as needed during the physical portions of integration
- FINAL THINGS TO DO: Set up code to identify when a peak has been reached, then send an update to Arduino saying the highest gain has been reached

***
4-18-2021
- Met with team to perform physical system integration
- Assisted with testing the stepper motor movement with Yagi antenna attached using Arduino and Simulink to read RTL-SDR

***
4-20-2021
- Met with Dr. Butka to discuss methods of implementing the software portion in MATLAB
- Solution:
     - Arduino moves the stepper motor in 10 degree increments
     - At each stop, the Arduino requests MATLAB over serial to provide an average gain over 0.5s
     - MATLAB reads the RTL-SDR over 0.5s and then provides the Arduino the average gain
     - The Arduino keeps track of the average gain at each increment and when done with the sweep points the antenna towards the highest gain

***
4-22-2021
- Met with team to create presentation for IEEE Daytona chapter meeting
- Created a nice video showcasing the simulated drone, Yagi antenna, and Simulink gain output

*** 
4-23-2021
- Decided on no team meeting today since we met up yesterday
- All that is left is software, plan is to get software done over this weekend and meet up on Tuesday to create the final video demo