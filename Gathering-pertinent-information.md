
# USELESS MACHINE                


## NEED STATEMENT              


There is a need for an innovative useless machine as an entertainment source in a company workplace. Company management expects the machine to aid for stress relieving of their employees.                 

## INTRODUCTION                     

A useless machine is a device which has a function but no direct purpose. It may be intended to make a philosophical point, as an amusing engineering hack, or as an intellectual joke.      
The most well-known "useless machines" are those inspired by Marvin Minsky's design, in which the device's sole function is to switch itself off by operating its own off switch and is known as the leave me alone box.Another example of an useless machine is the Unplugger which once activated crawls across the floor until it yanks its own cord out of the wall. More elaborate devices and novelty toys, having some obvious function or entertainment value, have been based on these simple useless machines.           
    

![](https://upload.wikimedia.org/wikipedia/commons/thumb/f/fb/UselessMachine.png/320px-UselessMachine.png)


Fig. 1 Leave me alone box               

![](http://s3.crackedcdn.com/phpimages/quickfix/2/0/1/160201_v1.jpg)                


Fig. 2 The Unplugger


## DIRECT SOLUTIONS

### 1. Fidget spinner

A Fidget spinner is a toy that consists of a ball bearing in the centre of the multi-lobed(typically two or three)flat structures made from metal or plastic designed to spin along its axis with little effort. Fidget spinner has been promoted as helping people who have trouble focusing or those who fidget to relieve nervous energy,anxiety,or psychological stress.

![fidget](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQDvtHtHD7IgXMgUUzozSo36IRbViNmuA235s2W_6FbpXoLZW_h) ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTZXwHtgvHLK66jtqjFNodMR7RhXW2oWC9uLQX7M3nhQdvNCWL7)           

                                                Fig. 1 Fidget spinner

### 2. RGB LED Cube



![](http://img.gunook.com/upload/8/e0/8e0170bf847368f674ad309702bba3c2_thumb.jpg)


Fig. 2 4x4x4 RGB LED Cube

Basically an LED cube is a 3 dimensional cube made up of Light Emitting Diodes (LEDs).
The cube has 64 LEDs which make up it's 4 layers(positives) and 16 columns(negatives). These are all wired to a Arduino Uno. An Arduino is a single-board microcontroller, intended to make the application of interactive objects or environments more accessible. The code is programmed in such a way that the Arduino Uno can control the individual LEDs to display various patterns.

[RGB LED Cube Demo](https://youtu.be/ly7p-gdOOjg)

## EXISTING SOLUTIONS               


### 1. Bluetooth Controlled LED Table     

It is a 12 x 12 pixel screen in a coffee table that can be controlled via bluetooth and used as a cool room light/to play games on it. A software called Glediator is used to create animations for the LEDs. The LEDs can be controlled from a phone by installing the Arduino bluetooth controller app.               
Some of the options in the Bluetooth menu are:             
1. SD Card - Plays animations stored on the SD card
2. Tetris
3. Snake
4. Pong
5. Dice - Random nuber generator between 1 and 6
6. High Scores - Displays high scores for tetris and snake        


![](https://i.pinimg.com/564x/28/d9/f0/28d9f0515f3342f76767b9114424441d.jpg)       


Fig. 3 Bluetooth Controlled LED Table      


### 2.Coke Piano/Launchpad       

![](http://i1.wp.com/crazymakerprojects.capnfatz.com/wp-content/uploads/2015/05/Arduino-Coke-Piano.jpg)      

Fig. 4 Coke Piano      

[Coke Piano video](https://youtu.be/Ttm62RBdOuo)         




The launchpad uses an arduino mega and a python script programmed with the PyAudio library. Basically, the launchpad can play any sound loop in .wav.      
The hardware (the protoboard with the arduino and components) is made of lots of transistors for 'body signal' amplification, so the coke can which is touched activates the transistor (BC548B NPN). The cokes are plugged in directly to the transistor's base with an wire. Then the arduino reads the data and sends it via serial to the python script.
 

### 3.Ball on plate PID controller     

![](https://i.ytimg.com/vi/K-F_T59ZDPw/hqdefault.jpg)      

Fig. 5 Ball on plate PID controller

 [ball on plate PID controller](https://create.arduino.cc/projecthub/davidhamor/ball-and-plate-c48027)     
 
 This system can move any ( heavier ) round element to any point of the surface to an accuracy of ± 1 mm.       
 System consists of 2 digital servo motors (Hitec HS-7955TG Ultra Torque), microcontroller Arduino MEGA 2560, and 4 wire 
 resistive touchscreen (7"). There is Linear-Quadratic (LQ) regulator with Kalman filter working as Linear-quadratic 
 estimator (LQE). 


### 4. Arduino LED musical water fountain

 
![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSREjTQOPS_BtUNV3iv1McNMxkcZJl812MymijjcrRCVDR8Uh2roA)


 Fig. 6 Arduino LED water fountain


The musical water fountain uses Arduino to control five water solenoids and five LED lights which dance to music.
The sound detector reads the sound level of surrounding level and gives a numerical value to it,if the value is above
a certain value(threshold value),a signal is sent to open the water solenoid allowing water to jet out-The 
corresponding LED light which is assigned to the solenoid lights up-when the valve again is below the threshold it then closes. 

  

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRJJO-7Qy-UbOvmfjVbrHtYvctA1YysubcgOhTd9nhs4aJPMIE14g)

Fig. 7 Arduino water fountain


## DIY PROJECTS RELATED TO USELESS MACHINE
* https://youtu.be/zdVB95kj5T8
* https://youtu.be/uUtAQnKdkY0
* https://youtu.be/Ttm62RBdOuo
* https://youtu.be/UVISquEcuzg
* https://youtu.be/Lbkw0LFVZDI
* https://youtu.be/L3l-zJafOnc
* https://youtu.be/qw8SQgetNPo
* https://youtu.be/EP2bWPwTVN4
* https://youtu.be/FeiwwyLWPMo
* https://youtu.be/YHNb84pfZGw
## COMPONENTS OF PROJECT

### Component Table

Components or Parts used 	Mechanism/working  principle 
identified	Links
Ardino mega	The Arduino Uno board is a microcontroller based on the ATmega328	https://www.theengineeringprojects.com/2018/06/introduction-to-arduino-mega-2560.html
DPDT Toggle switch	Working of DPDT Switch. DPDT is a double pole double throw switch. It routes two separate circuits, connecting each of two inputs to one of two outputs..	https://learn.sparkfun.com/tutorials/switch-basics/all
		
Servo motors	Working Principle of AC Servo Motor This error voltage is applied to the servo amplifier and then to the control phase of the motor. With the control voltage, the rotor of the motor rotates in required direction till the error becomes zero. 	https://en.wikipedia.org/wiki/Servomotor

		
		
Bluetooth Module	Communication principle. The Bluetooth standard is based upon a master/slaveoperational mode. The term "piconet" is used to refer to the network formed by one device and all devices found within its range	https://www.itead.cc/wiki/Serial_Port_Bluetooth_Module_(Master/Slave)_:_HC-05
Breadboard	Breadboards are designed to work with through-hole electronic components. These components have long metal leads that are designed to be inserted through holes in a printed circuit board (PCB) that are plated with a thin copper coating, which allows the components' leads to be soldered to the board.	https://en.wikipedia.org/wiki/Breadboard
 1x Arduino Pro Micro	The Arduino Pro Mini is a microcontroller board based on the ATmega328. ... The Arduino Pro Miniis intended for semi-permanent installation in objects or exhibitions. ... T	https://store.arduino.cc/usa/arduino-pro-mini
1x OLED Display
	An organic light-emitting diode (OLED) is a light-emitting diode (LED) in which the emissive ... AnOLED display can be driven with a passive-matrix (PMOLED) or ... 1 History. 1.1 The first practical OLEDs. 2 Working principle; 3 Carrie	https://randomnerdtutorials.com/guide-for-oled-display-with-arduino/
		




































































































References
1.	https://en.wikipedia.org/wiki/Useless_machine
2.	http://www.cracked.com/quick-fixes/8-overly-complicated-machines-that-have-zero-purpose/
3.	https://upload.wikimedia.org/wikipedia/commons/thumb/f/fb/UselessMachine.png/320px-UselessMachine.png
4.	https://www.instructables.com/id/Arduino-LED-Coffee-Table/?utm_source=newsletter&utm_medium=email
5.	https://www.youtube.com/watch?v=Ttm62RBdOuo&feature=youtu.be
6.	https://create.arduino.cc/projecthub/davidhamor/ball-and-plate-c48027
7. https://www.instructables.com/id/4x4x4-LED-Cube-Arduino-Uno/

