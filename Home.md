# Lab 3 - Circuit Analysis

# By: Brad Ballard & Christopher Sanders

# Summary
The whole purpose of this lab was to better our understanding of op-amps when they are placed  in a circuit. We had to properly wire an inverting op-amp into a circuit. Different resistors were used in the same type of amplifier to produce different values. Then we had to monitor input and output voltages through the amplifier and record them.

# Materials
The materials used in this lab were:

![](https://github.com/csandersc142/BAE305-Sp19-Lab4/blob/master/Op%20amp%20drawing%20chip.png)

An 8-prong DIP op-amp chip (main op-amp component), a breadboard, a Global Specialties DC power supply, resistors of various values, various strands of wire, and a potentiometer.

# Assembly Procedures
The first part of the lab was to construct the basic structure of an inverting op-amp. The first step in construction is to get a 10k potentiometer, two 68k resistors, several strands of wires and the power supply. The potentiometer is connected to the input end of the voltage and is also connected to ground. The center prong of the potentiometer is connected to one of the 68k resistors. Then the resistor is connected to the number 2 prong of the chip. Then the other 68k resistor is connected in parallel with the chip. This resistor is connected to the 2 and 6 prong. And the chip is connected to ground.

![](https://github.com/csandersc142/BAE305-Sp19-Lab4/blob/master/Circuit%201%20Drawing.png)

![](https://github.com/csandersc142/BAE305-Sp19-Lab4/blob/master/Circuit%201%20Setup.jpg)

For the second part of the lab, a 150k resistor is attached to the circuit before the potentiometer. Then the first 68k resistor is replaced with an 8.2k resistor and the second is replaced with 330k.

![](https://github.com/csandersc142/BAE305-Sp19-Lab4/blob/master/Circuit%202%20Drawing.png)

![](https://github.com/csandersc142/BAE305-Sp19-Lab4/blob/master/Second%20Circuit%20setup.jpg)

The third part of the lab has the same structure as the previous part but the 10k potentiometer is replaced with a 1k potentiometer. Then the resistors are changed. The resistor in front of the potentiometer is replaced with a 270k resistor. The resistor in series with the amplifier is replaced with a 1k resistor. Finally, the resistor in parallel with the amplifier is replaced with a 1.5 million ohm resistor.

![](https://github.com/csandersc142/BAE305-Sp19-Lab4/blob/master/Circuit%203%20Drawing.png)

![](https://github.com/csandersc142/BAE305-Sp19-Lab4/blob/master/Third%20Circuit%20Setup.jpg)

There was also a fourth section where we analyzed a voltage follower, integrating op amp, and a differentiating op amp.  Observations will be noted in the test results section.

# Test Equipment

2x Fluke 87 True RMS Multimeter

For Analyzing Only Section, the setup included a function generator and an oscilloscope

# Test Procedures

![](https://github.com/csandersc142/BAE305-Sp19-Lab4/blob/master/Measurements%20Setup.jpg)

The two Multimeters were connected to the circuit in all three parts of this lab in the same way. The circuit was assembled and the voltage produced by the DC power supply was set to 15 volts. The voltages into and out of the amplifier were then monitored on the the multimeter. The first multimeter was connected to a strand of wire coming out of the center prong of the potentiometer and was then grounded. This showed the voltage into the op-amp. The second multimeter was connected to the voltage out of the amplifier and was also grounded. This showed the voltage out.

Once all the testing equipment was connected to the circuit, the potentiometer was adjusted using a small screwdriver and at least eight different values were recorded off the two multimeters. This procedure was repeated in step 2 and step 3. Again, the multimeters were set up in the same way for every step.

![](https://github.com/csandersc142/BAE305-Sp19-Lab4/blob/master/Adjust%20Potentiometer%20Setup.jpg)

The above steps were repeated for each circuit once the voltage coming in was flipped to -15 volts.

# Test Results

![](https://github.com/csandersc142/BAE305-Sp19-Lab4/blob/master/Circuit%201%20Data.png)

![](https://github.com/csandersc142/BAE305-Sp19-Lab4/blob/master/Circuit%201%20Graph.png)

The first op-amp performed exactly (with very small, unseeable variation) as expected, even without accounting for differences in the real resistors versus what simulated resistors would behave like.  If there was a larger difference in resistors, then the ratio would be off in the inverting op-amp equation (which was used to find the expected value data set in all three circuits) and then the lines would not match up so evenly.

The “sweeps” at the end of the actual data values can be explained by the fact that the op-amp reaches its limit at 15 volts because that is what we are putting into the chip.

![](https://github.com/csandersc142/BAE305-Sp19-Lab4/blob/master/Circuit%202%20Data.png)

![](https://github.com/csandersc142/BAE305-Sp19-Lab4/blob/master/Circuit%202%20Graph.png)

The second graph shows that the voltages to not swing all the way to asymptotes as before, but the expected and found values are again very close.

![](https://github.com/csandersc142/BAE305-Sp19-Lab4/blob/master/Circuit%203%20Data.png)

![](https://github.com/csandersc142/BAE305-Sp19-Lab4/blob/master/Circuit%203%20Graph.png)

In the third graph above, we again see dramatic asymptotes indicating the end of output abilities for the op-amp.

When we observed the voltage follower circuit provided by our instructor, we saw that the voltage was the same on both meters.  We also saw that if the frequency of the wave was very high, the wave would be moving too fast and the op-amp would not be able to change the voltage fast enough to pick up the changes.

For the integrating op-amp, we observed that a sin wave makes a cos wave, a square wave makes a triangular wave where the positive part of the previous square wave was decreasing and vice versa.  The triangle wave had an output of a square wave.

For the differentiating op-amp, sin would go to negative cos, and triangle to square.  What was interesting was that the differentiation of the square wave gave a massive spike at the beginning or end of a “hump” in the square wave.  This would make sense as the slope is infinite when vertical.  We thought this may be useful to have an LED blink very quickly (if proper resistance measures were put in place) or something similar where a pulse of energy would be needed.

# Discussion

All of our circuits performed very well and gave yields very close to the expected theoretical gain.  Even without using the measured resistor values, the real circuit was very comparable to what we calculated.

The maximum constructable closed loop gain within one op-amp circuit starts to deteriorate when we start trying to get really high gains like times 1500, as we did in circuit 3.  Although our circuit performed very well, it was hard to get very precise adjustments when getting measurements and variations start to get somewhat more noticeable than before.  Since the voltage can only go so high and the input voltage can only get so low without just picking up a ton of noise, our circuit is starting to push on the upper realms of what can possibly be reliably built as a high-gain circuit (while still using relatively inexpensive parts).

The LM741 op amps are, as far as we could tell from our results and graphs, basically symmetric.  Negative and positive voltage performance is basically the same.

The integrating and differentiating circuits performed all operations as expected, as explained earlier in the test results section.

One issue we made sure to pay attention to in this lab was checking the power supply input once again.  The power supply often gives faulty readings of actual output voltage, so we made sure to adjust according to what our more precise multimeters said.

We also accidentally forgot to take the actual resistor measurements, but in doing so, we actually proved that our circuits could be built to work to an even more theoretical and exacting standard.  Our circuits had the error of the resistors and the op-amp to compare to and were still able to show that they could put out good voltage numbers.
