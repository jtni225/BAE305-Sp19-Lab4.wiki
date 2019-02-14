# Lab 4 - Op Amps

# By: Amelia Bolin, James Nichols and Thomas Ruggles
# Summary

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
3. The first Op Amp circuit was created following the schematic below.
\
![](https://github.com/jtni225/BAE305-Sp19-Lab4/blob/master/Lab%204%20Problem%201.png)
4. The second Op Amp circuit was created following the schematic below.
\
![](https://github.com/jtni225/BAE305-Sp19-Lab4/blob/master/Lab%204%20Problem%202.png)
5. The third Op Amp circuit was created following the schematic below.

![](https://github.com/jtni225/BAE305-Sp19-Lab4/blob/master/Lab%204%20Problem%203.png) 
# Test Equipment
1. DC Power Supply
2. Digital Multimeter
# Test Procedures
Dr. Dvorak connected the robot to his laptop via the USB port on the RedBoard and uploaded the test code. The robot was then powered on and observed for motion and change in wheel velocity in response to inputs from the line sensors.
# Test Results
The result of this project was a working robot that successfully responded to the test program. 
# Discussion
Our largest deviation from the instructions was our choice of wires. Instead of using a M/M and then F/F connection to the lines sensors as instructed, we used one M/F connection to simplify our design. Another important decision was the orientation of our arduino board. Orienting the power supply connection towards the same of the side of the battery pack as the connecting wire allowed an easier connection with less stress on the wires. Our design decisions were made to produce the most successful product: a robot with secure connections and structure to produce reliable performance in lab.