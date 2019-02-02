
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

![fidget](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQDvtHtHD7IgXMgUUzozSo36IRbViNmuA235s2W_6FbpXoLZW_h)    ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTZXwHtgvHLK66jtqjFNodMR7RhXW2oWC9uLQX7M3nhQdvNCWL7)           

                                                              Fig. 1 Fidget spinner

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

### 4. RGB LED Cube



![](http://img.gunook.com/upload/8/e0/8e0170bf847368f674ad309702bba3c2_thumb.jpg)


Fig. 6 4x4x4 RGB LED Cube

Basically an LED cube is a 3 dimensional cube made up of Light Emitting Diodes (LEDs).
The cube has 64 LEDs which make up it's 4 layers(positives) and 16 columns(negatives). These are all wired to a Arduino Uno. An Arduino is a single-board microcontroller, intended to make the application of interactive objects or environments more accessible. The code is programmed in such a way that the Arduino Uno can control the individual LEDs to display various patterns.

[RGB LED Cube Demo](https://youtu.be/ly7p-gdOOjg)


### 4. Arduino LED musical water fountain

 
![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSREjTQOPS_BtUNV3iv1McNMxkcZJl812MymijjcrRCVDR8Uh2roA)


 Fig. 7 Arduino LED water fountain


The musical water fountain uses Arduino to control five water solenoids and five LED lights which dance to music.
The sound detector reads the sound level of surrounding level and gives a numerical value to it,if the value is above
a certain value(threshold value),a signal is sent to open the water solenoid allowing water to jet out-The 
corresponding LED light which is assigned to the solenoid lights up-when the valve again is below the threshold it then closes. 

  

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRJJO-7Qy-UbOvmfjVbrHtYvctA1YysubcgOhTd9nhs4aJPMIE14g)

Fig. 8 Arduino water fountain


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
USELESS BOX MACHINE : Motor,Circuit board,Snap switch,DPDT Toggle switch,Two color LED,Battery Holder,100 ohm and 220 ohm resistors,Laser cut acrylic motor mount,base with mounting screw holes and arm, Screws, washers and nut,Set of four acrylic mounting washers.

USELESS BOX MACHINE CONTROLLED BY ARDUINO : Arduino Uno cardboard,3 servo motors,5 blue LEDs,2 green LEDs,1 red LEDs,3 switches,1 push button

COKE PIANO : Cola cans,Arduino Leonardo,Mpr121

DRUMSET WITH COKE : Multi-control board, USB cable, Cola cans, Alligator chip cable, Iron and copper wires, Wire stripper

LED COFFEE TABLE : Arduino Mega Board,Bluetooth Module,Addressable LED Strip Light WS2812B,Infrared proximity sensors,
Wood glue,Wood filler,Oil based paint,Rosewood stain 

ARDUINO RGB LED CONTROL : Arduino,RGB LED,Bluetooth Module, Jumpers ,Breadboard, Smartphone

MINI FOUNTAIN : 4x12V mini fountain,4 relay module, Arduino,12V power supply for the mini fountains,Female/Male to male jumper cables

HANDHELD GAMING : 1x Arduino Pro Micro,1x OLED Display,6x Tactile Push Button,1x Piezo Speaker,1x Common Anode RGB LED





































































































References
1.	https://en.wikipedia.org/wiki/Useless_machine
2.	http://www.cracked.com/quick-fixes/8-overly-complicated-machines-that-have-zero-purpose/
3.	https://upload.wikimedia.org/wikipedia/commons/thumb/f/fb/UselessMachine.png/320px-UselessMachine.png
4.	https://www.instructables.com/id/Arduino-LED-Coffee-Table/?utm_source=newsletter&utm_medium=email
5.	https://www.youtube.com/watch?v=Ttm62RBdOuo&feature=youtu.be
6.	https://create.arduino.cc/projecthub/davidhamor/ball-and-plate-c48027
7. https://www.instructables.com/id/4x4x4-LED-Cube-Arduino-Uno/

