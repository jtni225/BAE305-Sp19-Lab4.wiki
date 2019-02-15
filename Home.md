# Lab 4 - Op Amps

# By: Amelia Bolin and James Nichols
# Summary
The purpose of this lab was to construct several circuits containing operational amplifiers and then to determine their saturation points. 3 op-amps were built and measured: a unity gain op-amp, a moderate gain op-amp, and a high-gain op amp. Input and output voltages for each amplifier were measured using a digital multimeter and graphed using excel. Saturation points were determined by finding the output voltage which no longer changed on increasing input voltage. 

# Materials
The materials used to construct the vehicle are as follows
1. 10 kOhm Potentiometer
2. 8 pin DIP op amp
3. 2 68 kOhm Resistors
4. 150 kOhm Resistor
5. 8.2 kOhm Resistor
6. 330 kOhm Resistor
7. 270 kOhm Resistor
8. 1 kOhm Resistor
9. 1.5 MOhm Resistor
10. Various wires
11. Breadboard
# Assembly Procedures
1. The two outputs of the DC power supply were both set to 15 volts.
2. The ground of one of the outputs was then bridged with the power of the other output on the breadboard forcing that power output to then become the ground and forcing the ground of that same output to be -15 volts.

![](https://github.com/jtni225/BAE305-Sp19-Lab4/blob/master/Power%20Bridge.jpg)

3. The first Op Amp circuit was created following the schematic below.

![](https://github.com/jtni225/BAE305-Sp19-Lab4/blob/master/Lab%204%20Problem%201.png)

4. The second Op Amp circuit was created following the schematic below.

![](https://github.com/jtni225/BAE305-Sp19-Lab4/blob/master/Lab%204%20Problem%202.png)

5. The third Op Amp circuit was created following the schematic below.

![](https://github.com/jtni225/BAE305-Sp19-Lab4/blob/master/Lab%204%20Problem%203.png) 
# Test Equipment
1. DC Power Supply
2. Digital Multimeter
# Test Procedures
1. The first Op Amp circuit was constructed, as shown below, and the power supply was turned on.

![](https://github.com/jtni225/BAE305-Sp19-Lab4/blob/master/First%20Circuit.jpg)

2. The voltage divider (Vc) was connected to the positive power supply (+15).
3. The trim pot (variable resistor) was then adjusted to maximum resistance such that the input voltage (Vi) was zero.
4. The trim pot was then slightly adjusted to increase the input voltage.
5. Both the input voltage (Vi) and output voltage (Vo) were measured using the digital multimeter and the values were recorded.
5. This process was repeated until the saturation point of the Op Amp, the point in which the output voltage no longer changed, was reached resulting in approximately eight data points.
6. A plot was created showing the input versus output voltages.
7. These steps were repeated for the second and third circuits, shown below.

![](https://github.com/jtni225/BAE305-Sp19-Lab4/blob/master/Circuit%202.jpg)

![](https://github.com/jtni225/BAE305-Sp19-Lab4/blob/master/Circuit%203.jpg)
# Test Results
Part 1:   
![](https://github.com/jtni225/BAE305-Sp19-Lab4/blob/master/unity%20gain.png)

Part 2:    
![](https://github.com/jtni225/BAE305-Sp19-Lab4/blob/master/moderate%20gain.png)

Part 3:  
![](https://github.com/jtni225/BAE305-Sp19-Lab4/blob/master/high%20gain.png)

# Discussion
All of the circuits we created in this lab worked as expected. The unity gain op-amp in part a showed an inverse, linear relationship beetween Vin and Vout. This makes sense as the circuit was designed to give a gain of x-1. The moderate gain op-amp in part b showed inverse, increasing gain up until the amplifiers saturation point. The high gain amp in part c had the greatest gain, which can be seen by its steeper slope when compared to the other graphs. 
The saturation points we determined are the maximum voltages the op-amps can output, and occurs when the output is greater than the voltage source. Therefore, the gain of our op-amps was limited by the magnitude of our voltage source, which was set at +/- 15 V. As can be seen in the graphs, all the op-amps reached their maximum output voltage at or near to 15 V.
The op amps we worked with can be considered symmetric, because the gain produced was equal in magnitude regardless of the polarity of the input voltage. 