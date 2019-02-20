# Lab 4 - Op-Amps

## By: Greta Phillips, Alyssa Kelly, Collin O'Donnell

### Summary
The goal of this lab was to apply theoretical knowledge of operational amplifiers to construct basic amplifier and signal dependent circuits. Knowledge was further extended to discover the limitations and characteristics of each of the operational amplifiers. Op Amps were created using an 8 pin DIP op amp chip, and when building each operational amplifier, a voltage divider resistor circuit was included to provide an additional adjustable variable of the input voltage of the circuit. 

### Materials
* several different sizes of resistors
* wires
* breadboard
* 8 Pin DIP op amp chip
* Fluke digital multi-meter voltage probes
* DC Power supply

### Assembly Procedures

#### Part 1:
The circuit for resistors in series was assembled in PartSim and on a breadboard as shown in figure 1 and 2.
<img src="https://github.com/glph223/Lab-3-Circuit-Analysis/blob/master/IMG_0085.jpg" width="400" >
_figure 1_

<img src="https://raw.githubusercontent.com/glph223/Lab-3-Circuit-Analysis/master/IMG_7118.jpg" width="400" >
_figure 2_

#### Part 2:
The circuit for resistors in parallel was assembled in PartSim and on a breadboard as shown in figure 3 and 4.

<img src="https://raw.githubusercontent.com/glph223/Lab-3-Circuit-Analysis/master/IMG_0086.jpg" width="600" >
_figure 3_

<img src="https://raw.githubusercontent.com/glph223/Lab-3-Circuit-Analysis/760c3f92029daf23653e28a94c4f63dc1f7b32f2/IMG_7119.jpg" width="500" >
_figure 4_

### Test Equipment
* Global Specialties Model 1301A D.C. Power Supply
* Fluke 87V Digital Multimeter 

### Test Procedure
#### Part 1: Series
The circuit from Part 1 of the Assembly Procedures was built on PartSim as well as on a breadboard. Using voltage probes, the voltage drop across each resistor was measured on the breadboard. Voltage values across each resistor were also obtained from the PartSim simulation. The lab manual instructs a measurement of the current in the circuit using a current probe. However, due to a lack of a functional current measurement source, current was not measured in the physical circuit. Although current was not able to be physically measured, current in the circuit was measured in the PartSim simulator. The voltages obtained from the physical breadboard and the voltages obtained from the simulator were compared, and no statistically significant differences were noted in the values. 
![](https://raw.githubusercontent.com/glph223/Lab-3-Circuit-Analysis/master/Lab3%20Part%201.png)

#### Part 2: Parallel
Test procedure for Part 2 is the same as Part 1, however the circuit under consideration is pictured in Part 2 Assembly Procedures. Voltage probes were used to measure the voltage drop across all resistors on the physical breadboard and results were verified by the simulation in PartSim. Physical current values were unable to be obtained due to a lack of physical current measurement device. Current measurements were obtained only from PartSim. Values for voltage from both the physical circuit and the simulated circuit were compared and no statistically significant differences in values were noted.   
![](https://raw.githubusercontent.com/glph223/Lab-3-Circuit-Analysis/master/Lab%203%20Part%202a.png)
![](https://raw.githubusercontent.com/glph223/Lab-3-Circuit-Analysis/master/Lab%203%20Part%202b.png)

#### Part 3: Potentiometer
Given a sensor that ranges from 0-19.65kOhms and a 14.1V input voltage, determine the correct resistance 'R?' to place in series with the sensor 'Rpot' to yield a voltage output between 0-5V across the sensor. 

A circuit was constructed with a sensor ranging from  0-19.65kOhms, an input voltage of 14.1 V, and a potentiometer. Calculations were performed using the voltage divider equation to determine the required resistance of the resistor to yield a voltage output between 0-5 Volts. 

### Test Results
*** Part 1 and 2 work ***
![](https://raw.githubusercontent.com/glph223/Lab-3-Circuit-Analysis/master/IMG_0087.jpg)
*** Part 3 work ***
![](https://raw.githubusercontent.com/glph223/Lab-3-Circuit-Analysis/master/IMG_0088.jpg)
### Discussion
Calculations for Question 1 in the lab manual are shown in the Test Results section. These calculations for circuit 2 are valid due to Kirchoff's Current Law stating that the sum of the currents going into the node is equal to the sum of the currents leaving a node. 


Question 2 refers to the branches present in circuit 2. These branches are shown in the Test Results section. Branches 1 and 2 have the same voltage, and branches 3 and 4 have the same voltage. Question 3 refers to the difference in voltage across some branches. There is a difference in voltage across some branches because voltages across parallel elements (with no other elements between them) are the same. Introducing an element, and therefore a new node, between elements in parallel, the voltage across the branches after the introduction of the element will not be the same as those before. 

Question 4 through question 7 have to do with the potentiometer circuit. Calculations for Questions 4-6 are shown in Part 3 of the Test Results section. In Question 7, because the current in the circuit is < 0.4mA, yes the sensor will work in the circuit. 