# Lab 5-Microcontrollers
# By: Lukas Banhidy, AJ Smith, and Stephen Woolums
# Summary
The goal of this lab was to use the Arduino board and program to familiarize everybody with the basic uses of Arduino by assembling circuits and writing codes. 
# Materials
Materials used were a bread board, resistors and wires, a potentiometer, a LED, and Arduino board with software.
# Assembly Procedures
The only assembly for this lab was building the circuit as specified by the schematic and changing the coding as needed for each circuit iteration.

![Part 1: Connecting the Arduino to the computer]( ![](https://github.com/LSBA227/BAE305-Sp19-Lab5/blob/master/step1.jpg))

# Test Procedure 
After the construction of each circuit, the coding was written for the specific task given for the circuit and was tested by verifying, uploading, and and running the program through the Arduino.
# Test Results
The results from each circuit iteration can be found in the images below:

Part 2:
This program had the LED illuminate and shut off at specified intervals continuously. 

![](https://github.com/LSBA227/BAE305-Sp19-Lab5/blob/master/step2.jpg)
![](https://github.com/LSBA227/BAE305-Sp19-Lab5/blob/master/arduino2.png)

Part 3: 
This program provided a read out from the center pin of the potentiometer which would change with the variable resistance of the potentiometer.  

![](https://github.com/LSBA227/BAE305-Sp19-Lab5/blob/master/step3.jpg)
![](https://github.com/LSBA227/BAE305-Sp19-Lab5/blob/master/arduino3.png)

Part 4:
This program provided a read out of the voltage, from 0V to 5V, at the center pin of the potentiometer which would change with the variable resistance of the potentiometer.

![](https://github.com/LSBA227/BAE305-Sp19-Lab5/blob/master/arduino4.png)

Part 5:
The program in this step first involved changing the pin from A0 t A1 and then created a culmination of two potentiometers, one in both pins A0 and A1, and provided variable voltage values from 0V to 5V for each.

![](https://github.com/LSBA227/BAE305-Sp19-Lab5/blob/master/step4.jpg)
![](https://github.com/LSBA227/BAE305-Sp19-Lab5/blob/master/arduino5.png)

Part 6: 
The program for this step utilized a push button to read out values of 0 when untouched or 1 when the button was pressed.

![](https://github.com/LSBA227/BAE305-Sp19-Lab5/blob/master/step6.jpg)
![](https://github.com/LSBA227/BAE305-Sp19-Lab5/blob/master/arduino6.png)

Part 7: 
This program would a combination of the code from the button and the LED. When the button was actuated, the LED would illuminate and would go out when the button was released.

![](https://github.com/LSBA227/BAE305-Sp19-Lab5/blob/master/step7a.jpg)
![](https://github.com/LSBA227/BAE305-Sp19-Lab5/blob/master/step7b.jpg)
![](https://github.com/LSBA227/BAE305-Sp19-Lab5/blob/master/arduino7.png)

Part 8: This program would vary the brightness of the LED as the resistance value on the potentiometer was changed.

![](https://github.com/LSBA227/BAE305-Sp19-Lab5/blob/master/step8.jpg)
![](https://github.com/LSBA227/BAE305-Sp19-Lab5/blob/master/arduino8.png)

# Discussion
The declaration is comments at the beginning of a program that explain to the user what the program is doing. Following this is the setup section. The setup section runs once the code begins and lays the foundation for actions to happen later on in the program. After the setup section comes the loop section. This section runs over and over until it is turned off or reprogrammed and it is the location of the main actions of the program are at.

For the codes that went with each circuit, mild modifications were made to allow the program to run. Examples of these modifications include changes to variable names and additional code to change the read out value to a voltage value by doing an algebra step, as seen in steps 4 and 5. However, these changes that we made did not change the schematic of the circuit.
 
The logic used for the push button LED in step 7 utilized and "if" and "else" statement in the program. The reasoning behind this is it tells the circuit to do a specific task (illuminate the LED) if a specific input occurs (button depressed), otherwise it is to follow the task that the "else" statement gives (LED off) and it continually loops through this process with whatever set delay interval being the only thing to slow it down.