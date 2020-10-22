9/22/20 So far, haven't done too much. Have gone over the product backlog and met with the customer and product owner. Been dealing with personal issues the last few weeks and the team has been great and covering for me. 

9/25/20 Added to the SRS document

10/7/20 Worked with Krishna to get the motor working
	- It turns 360 constantly
	- Turns 360 then reverse
	- Turns 180 then reverse
	- Takes tiny steps
	- Takes small step then reversed
	- Capacitor heats up really fast, so can't use it for too long

10/14/20 Got motor from Krishna
	- Need to get the motor to output the angle, and slow down its rotation speed
	- Downloaded Arduino IDE to work on it

10/20/20 Worked on motor
	- Used base code that Krishna and I made earlier
	- Was able to get the rotation speed down by changing one variable
		○ Will be very easy to change in the future if needed to spin faster or slower
	- Figuring out the angle was tougher
		○ 6400 steps is 360 degrees, so 1 step is 0.05625 degrees
		○ 1 degree is 17.7778 steps
		○ Having it spin at 17.7778 steps with no delay
		○ Takes angle after every completion of steps
		○ Multiplies "steps" by 0.05625 to get degrees and adds it to angle
		○ Once it reaches 360, it will reset the angle
		○ If we have it rotate in the other direction, changes will need to be made for recording the angle

10/20/20 Standup Meeting
Will talk about
               -getting motor to rotate slower
               -Figuring out how to calculate the angle/display the angle
               -Rest of the team will talk about what they did

10/22/20 
Working on SRS