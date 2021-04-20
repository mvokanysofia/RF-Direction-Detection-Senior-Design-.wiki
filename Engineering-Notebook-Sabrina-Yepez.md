# Sabrina's Engineering Notebook
_Dr Butka RF Loop Antenna_

## February 2nd, 2021
* Senior Design class meeting
    * Updated Dr Liu on meeting time with customer
* First customer meeting of the Semester with Dr Butka
    * Set project goals
        * Characterize the antenna we currently have
        * Modify Software Defined Radio (SDR) to not frequency hop
        * Have the SDR connect from the Arduino
* Defined a team meeting time to work on Product BackLog

## February 3rd, 2021
* Zoom meeting with team
    * Revised the product vision
    * Updated the Product BackLog
    * Assigned Tasks to Team Members
        * Kyle and I were assigned to the Antenna Characterization task

## February 4th, 2021
* Senior Design class meeting with Dr Liu
    * Discussed feedback from the customer meeting
    * Reviewed Product Vision
    * Reviewed Product BackLog

## February 5th, 2021
* In Person Group Meeting
    * Ran the system at its current state
    * Defined where the frequency hopping was occurring
    * Brainstorm different plan of actions to minimize frequency hopping

## February 8th, 2021
* Antenna Charaterization in the WiDE Lab with Kyle
    * Trained with Blake on using anechoic chamber
    * Ran calibration antenna in anechoic chamber
        * Calibration Antenna mounting platform broke mid-calibration
        * Blake is creating a new calibration mounting platform
        * Continue to use the calibration data for rough estimate on testing. Results will not be fully accurate (± 3dBi).
    * Ran loop antenna in anechoic chamber
        * Data is waiting to be analyzed

## February 9th, 2021
* Senior Design Zoom Meeting
    * Class discussion
    * Informed Dr Liu of current progress in antenna characterization
* Met with Blake to review results from the loop antenna characterization
    * Antenna did not react as expected. In the Theta axis, there was no change in signal transmission. 
        * There should be spikes after every 90 degree change in the Theta axis (full transmission/no transmission)
        * The antenna is designed as an open wire loop with both ground and positive running through the same wire, which is throwing off the signal transmission.
    * Antenna needs to be redesigned. Here are a few ideas:
        * Use a Balun port to join both sides of the antenna
        * Recreate loop antenna with a coaxial cable
        * Use a lumped element connector between both ends of the antenna wire
        * Make a dipole antenna instead

## February 10th, 2021
* Researched feasibility of a PCB antenna design from Open Source Instruments.
    * PCB version of the loop antenna requires a 3dB Attenuator for coaxial cable processing
    * Gerber Files for the PCB Loop antenna is available online. 
        * Will try to import to LPFK
        * Need to determine PCB material
            * PCB needs to be at least 3 times the skin depth of the material.
            * Copper has a skin depth of 2.16 microns.
            * Minimum thickness needed would be 6.48 microns.
            * WiDE has R04003C 0.5 oz/sqft (17.5 microns) for the PCB design
    * Connects via SMA port and 50Ω coaxial cable
        * Determine if SDR is matched to 50Ω or requires impedance matching.

## February 11th, 2021
* Worked on SRS initial release with team. Sections worked on:
    * Section 1
    * Section 2
* Senior Design Zoom Meeting with Dr Liu
* Informed team of Antenna Characterization results
    * Discussed all possible redesign option
* Researched broad spectrum frequency hopping
    * Frequency hopping is determined by carried pusedorandom frequency pattern

## February 15th, 2021
* Found a few instructional links on how to build a loop antenna
    * We may need to redesign antenna on HFSS to simulation antenna characteristic
    * Coaxial cable circumference of loop antenna determined to be 2.7541 cm operate in 915 MHz
* Asked Dr Rojas for permission to use LPKF for loop antenna manufacturing. 
    * Approved
    * Antenna manufacturing training on LPKF scheduled for Wednesday February 17th

## February 16th, 2021
* Created SRS Version 2.2 (Version 5) document and added section prompts
* Worked on SDD Version 2.1 (Version 4)
    * Created Document
    * Formatted Document 
    * Sections worked on:
        * 1.1 Purpose and Scope
        * 1.2 Executive Summary
        * High-level system architecture 
        * 1.2.1 System Overview
        * 1.2.2 Design Constraints
* Customer meeting:
    * Informed customer of current antenna redesign plan
    * Customer expressed concern about testing commercial antenna from last semester
        * Was asked to pause antenna redesign until commercial antenna was tested

## February 17th, 2021
* Received antenna manufacturing training
    * Learned to manipulate .dxf files on LPKF CircuitPro software to produce desired antenna

## February 18th, 2021
* Revised SDD Version 2.1
* Uploaded SDD Version 2.1 onto GitHub
* Created antenna redesign plan for Sprint 2

## February 18th, 2021
* Team will create 2 antennas designs
    * I will design, simulate, manufacture, and test PCB loop antenna
    * Kyle and Cassandra will design, simulate, manufacture, and test coaxial and balun loop antenna
* Updated Product Backlog

## February 19th, 2021
* Group meeting:
    * Updated Kyle and Cassandra on the goal for next semester coaxial antenna
    * Discussed software update

## February 23rd, 2021
* Identified products that need to be ordered for PCB loop antenna
    * right angle SMA connector
    * Consolidated RG58A/U 50 ohm Coaxial Cable
* Approved by Customer to continue with Antenna Characterization

## February 24th, 2021
* Worked on Sprint 1 Presentation
* Researched into the expected radiation measurements of a loop antenna
* Identified a Skin Effect Issue on the previous antenna 

## February 25th, 2021
* Team Meeting:
    * Finished up Sprint 1 Presentation
    * Reorganized presentation for better flow
    * Delegated slide presentation to certain people
* Class Meeting:
    * Presented Sprint 1 Presentation
    * Attended Classmates Sprint 1 Presentations

## March 1st, 2021
* Identified coaxial jumper cable for PCB antenna
* Found a SMA PCB connector in the WiDE lab for the PCB antenna
* Updated PBL
* Designed initial PCB antenna on the LPKF ProCircuit software
* Began micromachining PCB antenna
    * LPKF Error: Insufficient under pressure - please check exhaust!

## March 2nd, 2021
* Informed Dr Rojas about LPKF error
    * Contacted LPKF customer support for assistance
        * Response: Error is due to material not being fully on the manufacturing table. Will need to utilize tape to get material secured on the manufacturing table. 
* Manufactured Version 1 of the PCB Antenna
    * Missing Heat and Hatch tool paths, so it did not remove the copper layer as expected
        * Solution: There were 2 board outlines. I deleted one of the outlines and made it into a closed path. Recalculating the tool path added the heat and hatch layer
* Started calibration on new tool paths 
    * Goal: Fully remove copper and exposed the substrate where needed.

## March 3rd, 2021
* Finished tool path calibration
* Updated hardware aspects of the SRS V5
    * 1.1 System to be Produced
    * 2.1 Assumptions
    * 2.3 Event Table
    * 3.2.2 Hardware Interfaces
    * 3.2.4 Communication Interfaces

## March 4th, 2021
* Class zoom meeting:
    * Updated Dr Liu on progress

## March 5th, 2021
* Manufactured PCB loop antenna on the LPKF
* Attended team meeting to go over hardware and software plans

## March 8th, 2021
* Added solder on the PCB antenna through holes so that the loop antenna would be connected to ground
    * Tried using 0.6mm vias, but the PCB material was too thin for proper placement
* Soldered the SMA connector of the PCB loop antenna
* Measured the S11 of the loop antenna on the ENA signal analyzer
    * Unmatched at the 900 MHz to 930 Mhz range (measured a constant -10 dB)
    * Talked with Kyle and found that the antenna was coupled using capacitors
        * Need to use smith chart to figure out the required capacitance to make the antenna matched at 915 MHz

## March 9th, 2021
* Asked Sofia to simulate the S11 data on ADS
    * ADS on my computer crashes before I can run the simulation.
    * Asked IT to download ADS on the WiDE computer, but running into scheduling conflicts
* Updated PBL

## March 10th, 2021
* Worked with Kyle and creating and updating Test Plan documentation from a hardware perspective

## March 11th, 2021
* Calculated component values for antenna LC matching circuit
    * Capacitor = 1.64pF
    * Inductor = 6.15 nH
        * Verified using ADS simulation
* Checked WiDE Lab inventory for components
    * Only inductor we have is 250 nH
* Shorted PCB Antenna
    * Measured S11 and got the same results
    * Antenna works great... in the 7.5 GHz range. Not suitable for our applications
        * Antenna is not scaled properly, should have a 3 cm circumference. The one from the dxf file is much larger. 
        * Will attempt to model PCB on HFSS and run simulation there.

## March 12th, 2021
* Attended group meeting
    * Informed group that the open source PCB antenna did not work in our frequency range
    * Asked Kyle to send his HFSS files so that I could use it as a template for a new PCB design

## March 17th, 2021
* Updated SDD from a hardware/antenna perspective
* Uploaded SDD to github
* Received HFSS file from Kyle

## March 18th, 2021
* Researched PCB loop and dipole antenna designs
    * Relatively new field of RF due to the affects of the dielectric on radiation patterns
    * Due to time constraints, shifting focus to the two antennas we already have

## March 19th, 2021
* Attended group meeting
    * Updated team on PCB antenna findings
    * Made a plan with Kyle to manufacture and test the antennas next week

## March 22nd, 2021
* Manufacture 2 Coaxial loop antennas with Kyle
    * Note: the coaxial cable has a 75 Ohm impedance, which is fine for testing purposes, but may need to matched for system integration 
    * Waiting on SMA connector adapter to arrive to test these antennas. 

## March 23rd, 2021
* Asked Sofia and Cassandra to look into the possibility of designing a 33-cm band PCB antenna 
    * If successful we can document our findings in a research paper by the end of the semester (time permitting)
* Customer Meeting:
    * Decided to disregard all other antenna options and shift our focus on system integrations
    * Need to create platform for Yagi antenna and see if the stepper motors can handle the weight of the antenna
* Coaxial Loop Antenna Testing
    * We received the SMA connector adapter
    * Connected the coaxial loop antenna, adapter, and VNA together and recorded results
    * Uploaded results on ADS to plot
    * Both antennas acted like a short circuit with no real radiation pattern
        * Coaxial Loop antenna is not functioning properly. Needs redesign.

## March 24th, 2021
* Worked on Sprint 1 Presentation
* Updated Sprint Backlog

## March 25th, 2021
* Presented Sprint 1 Presentation

## March 30th, 2021
* Sprint 2 retrospect
    * Updated sprint backlog to account for system testing and antenna mounting
    * Brainstormed ideas on how to design the yagi antenna mount
    * Scheduled a time to get yagi antenna measurements to incorporate to the antenna mount design
* Senior Design Class meeting
    * Reviewed updated sprint backlog with Dr Liu
* Customer Meeting:
    * Discussed plan of action for sprint 3 with customer

## March 31st, 2021
* Meet with Kyle to work on the 3d printing mount
    * Brainstormed a plan for the mount
    * found necessary nuts and bolts for the mount design

## April 2nd, 2021
* Created Test Plan V2
    * Changed all instances of loop antenna to Yagi antenna as needed
    * Updated test status on the antenna requirements

## April 6th, 2021
* Senior Design zoom meeting:
    * Discussed Test plan update with team and Dr Liu
        * Tested to be run on system are all on the test plan, and plans for testing have started
* Customer Meeting:
    * Updated customer on current status of the system testing
        * Customer urged us to get started with full system testing as soon as we can

## April 15th, 2021
* System Testing:
    * Mounted Yagi Antenna onto 3D mount and stepper motor
        * 3D mount hole for stepper motor was too small
            * Manually made hole bigger
        * Yagi antenna was tipping over to one end
            * added weights from screws and old mounts to try and balance the system out 
        * Stepper motor was rotating instead of yagi antenna
            * Need to design something to keep the stepper motor in place

## April 16th, 2021
* Team meeting:
    * Discussed plan for mounting the Yagi antenna
    * Scheduled meeting on Sunday to work on mounting the entire system to a wooden base

## April 18th, 2021
* System Testing:
    * Mounted stepper motor onto a wooden base plate with double sided tape
        * Stepper Motor was held in place sturdily 
    * Hardware has been successfully tested and mounted to system
    * Few software functionalists left to implement and test