
***
# Bluetooth Controlled and Self Driving Rover
![](https://github.com/collingardner/RoverProject/blob/master/Pictures/Rover.jpg?raw=true)

***

# The Plan
## Overview
The goal for this project was to build a bluetooth controlled rover that also has a self driving feature.  The rover is powered by an Arduino Uno.  The Arduino Uno was interfaced with a bluetooth chip and an ultrasonic sensor.  My [program](https://github.com/collingardner/RoverProject/blob/master/RoverProject/controlMod.ino) was coded in Arduino Language.  
## Detailed Description
 The bluetooth chip enabled the rover to be remote controlled by users from their phones via app.  The ultrasonic sensor was used for object detection and avoiding collisions.  Users can drive the rover, and also press a button that allows the rover to drive forward on its own until it gets close to an object, stopping itself, and notifying the user they need to take back over the controls to get the vehicle out of trouble.  A rover kit was used to create the vehicle. This included a rovershield to operate the 2 tracks that were powered by 2 DC motors.  The kit also consisted of a chassis and base that housed the Arduino.  The coded module was created using the Bluetooth module that came from Adafruit's Libraries.  Then some components of an ultrasonic library were added to my code.  Finally, I took a basic module from DFRobotshop that the rovershield used that only allowed it to drive straight.  From this, I created  reverse, stop, turnLeft, forward, and turnRight functions.  The vehicle is controlled through Adafruit's Bluefruit LE Connect application run through IOS or Andriod devices, and uses the controller application to interact with the sketch.  In this there is a set of cardinal arrows, and buttons 1 - 4.  The user can use the arrows to manually drive the rover.  Buttons 1 and 2 allow the user to either set the speed in low or high mode respectively.  The default speed is high.  Button 3 sets the rover in self driving mode.  In this mode, the rover drives forward, and the ultrasonic sensor is run.  If the ultrasonic sensor is detects an object with 10 cm in front of the rover, it stops the vehicles motion.  Then in the UART part of Adafruit's Bluefruit LE Connect application, a message is sent to the user from the bluetooth chip, notifying them of a collision avoided. Then it messages them that they have to take back control of the vehicle and remove it from any potential danger before they can set it in self driving mode again.  
# The Chips
## **Bluefruit LE UART Friend**
![](https://github.com/collingardner/RoverProject/blob/master/Pictures/bluetoothchip.jpg?raw=true)
* Created by: Adafruit
* Cost: $17.50
* Operates at 5V
* 6 pins

* VIN: for power supply. Connected to 5V pin on the Arduino Board
* GND: The common GND pin for power and logic.  Connected to GND pin on the Arduino Board
* TXO: This is the UART Transmit pin out of the breakout. Connected to Pin 11 on the Arduino Board. 
* RXI: This is the UART Receive pint into the breakout. Connected to Pin 10 on the Arduino Board.
* CTS: Clear to Send hardware flow control pin into the breakout. Connected to Pin 12 on the Arduino Board.  This pin is used to send dtat back the microcontroller over the TXO pin
* RTS: Read to Send flow control pin out of the module. Connected to Pin 4 on the Arduino Board.
* MOD: Mode selection. The Bluefruit has two modes Command and Data. Connected to Pin 13 on the Arduino Board. This project only has the chip in command mode
* DFU:  This is for the firmware update of the chip.  This project does not use this pin
* IOS and Andriod apps to use with it
This chip is used in the project to get the users input for the controls.  The Adafruit IOS app is used to get the users input.  I used code from the controller library in my module.  This helped to easily interface the bluetooth chip to the Arduino.  The code borrowed sets up the chip with the Arduino, and allows devices to detect it and connect with it.  Once connected, I use the portion of the controller code that waits for the packets to be sent from the application via the Controller mode in the app.  This allows the rover to be driving, speeds to be changed, and set it into self driving mode  I also borrowed some code from the bleuart_cmdmode library.  With this, I was able to send messages to the device connected to the bluetooth chip when the device was using the UART mode of the application.  This gives the user feedback on why the vehicle stopped. Notifying them they avoided a collision, and what the controls are to continue operating it. 

![](https://github.com/collingardner/RoverProject/blob/master/Pictures/bluetoothschematic.png?raw=true)
***

## **HC-SRO4 Ultrasonic Ranging Sensor**
![](https://github.com/collingardner/RoverProject/blob/master/Pictures/HC-SR04-Ultrasonic-Sensor.jpg?raw=true)
* Cost: $2.99
* Created by: Banana Robotics
* Operates at 5V
* Range from 3 cm - 4m
* Accurate within 3mm
* 4 Pins
* VCC - for power supply. Connected to 5V pin on the Arduino Board
* GND: The common GND pin for power and logic.  Connected to GND pin on the Arduino Board
* Echo- The signal that receives the returned radio wave from the sensor after it is deflected from an object. Connected to Pin 3 on the Arduino board
* Trig -The signal that sends out the radio wave from the sensor. Connected to Pin 2 on the Arduino board 
This chip is used in the project to detect objects for object collision.  It operates when the vehicle is in selfdriving mode, after the user has pressed button 3 in the controller mode of the app.  If an object is detected within 10 cm in front of the rover, it tells the rovershield to stop.  The chip works by sending a radio wave from one of the sensors on front of it, and then other sensor waits for the radio wave to be deflected.  A calculation is then done to determine the distance of the objects in cm.   I used and modified some code from a library to use the sensor in my project. 

![](https://github.com/collingardner/RoverProject/blob/master/Pictures/ultrasonic%20sensor%20sch.png?raw=true)
***

## **DFRobotShop Rover Mobile Robot Shield**
![](https://github.com/collingardner/RoverProject/blob/master/Pictures/rovershield.jpg?raw=true)
* Created by: Robotshop
* Cost: $34.99
* Includes on board 3.7V Lipo charger, On/Off Switch, XBee headers, IR receiver
* Arduino Shield-compatible
* The project uses 4 pins
* Pin 5 = Right Motor Pin.  For Speed control
* Pin 6 = Left Motor Pin.  For Speed control
* Pin 7 = Right Direction Pin. For Direction Control
* Pin 8 = Left Direction Pin. For Direction Control
* Pin 9 - IR Receiver Pin.  This is not used in this project. 
The Rover Shield is used with a Rover kit.  It allows the Arduino to be powered using a 3.7 LiPo battery, and also an onboard charger for that battery. It charges via micro USB. The shield allows for control of two small, low voltage gear motors. These motors give full control over speed and direction.  These power the twin motor gear box, which in turn powers the rubber tracks.  The Arduino is housed in a the rover's frame.  DFRobot shop provided a very basic library for the rover to drive forward at full speed.  Using this libary, I created driving methods for the rover to drive forward, reverse, turn left, turn right, and stop.  I also was able to give the rover 2 operating speeds. 

# The Circuit
![](https://github.com/collingardner/RoverProject/blob/master/Pictures/Circuit.png?raw=true)
Above is the schematic for the circuit.  The rovershield has pins on the bottom of it that plug into the Arduino.  But pins 5 - 9 are the only pins that are actually inputted and outputted.  Pins 1 and 2 where also outputted to sensors from the rovershield.  I did not use these sensors, but also could not and did not need those extra pins.  The 2 green pins on the back of the shield have wires running that connect to them power the motors.  The Ultrasonic sensor uses pin 3 for the echo signal on the chip and pin 2 for the trig signal on the chip.  I chose these pins because the sensor sits on the front of the rover, so I needed pins on the front of the Arduino.  The bluetooth chip used pins 4, 10, 11, 12, and 13.  These pins were used because the chip fitted best on the back of the rover.  Both the VCC and GND wires from the Ultrasonic sensor and bluetooth chip were soldered together and then connected to the 5V pin and GND pin on the chip.  Below shows the circuit of the my project combined with the rover kit. 


![](https://github.com/collingardner/RoverProject/blob/master/Pictures/TopCircuit.jpg)
# The Code
## Setting up
![](https://github.com/collingardner/RoverProject/blob/master/Pictures/libariessetup.PNG?raw=true)

I used the code from the controller example codefrom Adafruit.  This provided a great skelaton that had to be edited and configured correctly for my bluetooth chip.  Above is the code that includes the adafruit_ble, and LE_UART libraries.
This is code borrowed from Adafruit that creates the Adafruit_BluefruitLE_UART object called ble. It takes in the parameters of the chips SoftwareSerial, which consists of the TXD and RXD pins, and the Mode, CTS, and RTS pins. This object allows us to send messages to the IOS application using the ble.print function.  Next we have code that sets up the functions to read and parse the packets that are sent via bluetooth through the IOS application.  Finally, the echo function is disabled, a while loop is used to wait for the connection that has a delay of 500 ms, and the chip is set into data mode.  Data mode is the only mode that is used in our project so this is all we need.
 
![](https://github.com/collingardner/RoverProject/blob/master/Pictures/setupImage2.PNG?raw=true)
![](https://github.com/collingardner/RoverProject/blob/master/Pictures/setup3.PNG?raw=true)

***

## Pin Assignments
![](https://github.com/collingardner/RoverProject/blob/master/Pictures/PinAssign1.PNG?raw=true)
![](https://github.com/collingardner/RoverProject/blob/master/Pictures/pinassign2.PNG?raw=true)
Above is the code for the pin assignments for the Ultrasonic Sensor and Rover shield.  The pins for the bluetooth chip, I had to do it in the BluefruitConfig.h file that came with controller example code.  In this I had to change the pins to be set to the pins I wired them to on my rover.  Below is the code the pin setup in the BluefruitConfig.h file

![](https://github.com/collingardner/RoverProject/blob/master/Pictures/definingPinsPNG.PNG?raw=true)

***

## Traveling Methods

![](https://github.com/collingardner/RoverProject/blob/master/Pictures/TravelingModes.PNG?raw=true)

The code above is for the rover traveling methods.  I used the code from the BasicRoverCode.ino file.  This file only had the forward function in it.  From the forward function, I was able to figure out functions for turning left, turning right, reverse, and stop.  All functions take in the char variables of leftspeed and rightspeed when they are called.  Both variable are initialized with a value of 255.  The forward method writes the speed of the left motor pin with leftspeed, and the right motor pin with rightspeed.  Then the left direction and right direction pin was written to low since that input makes both of the tracks rotate forward.  The reverse, turnLeft, and turnRight also all write the speed of the left motor pin with leftspeed, and the right motor pin with rightspeed.  The reverse function then sets the left and right direction pins to high, the method that makes the tracks go in reverse.  The turnLeft function rights the left direction pin to high, while right direction pin is set to low.  This makes the left track rotate backwards, and the right track rotating forward, causing the rover to turn left.  The turnRight function does the opposite.  It sets the left direction pin to low and the right direction pin to . This turns the left track forward, and the right track backwards, turning the rover left.  The stop function sets both the left and right motor pins to low.  This makes the tracks note move, therefore the direction pins do not need to be set.  The collisionStop function does the same thing, it also gives a delay of 10 seconds the delay(10000) function does this and will print to the UART mode in the phone application that a Collision was avoided, and tells the user the instructions on how to get it moving again.  This time delay is used to give the message enough time to be transmitted through the phone, and the user enough time to open the UART mode on the phone.

***

## Distance Calculation
![](https://github.com/collingardner/RoverProject/blob/master/Pictures/distanceCalc.PNG?raw=true)
The code above is used for the distance calculation.  The digitalWrite function writes the triggerPin to high, then a  10 ms delay occurs, followed by digitalWrite to triggerPin set to low.  This triggers a wave to be formed like a blinking led. This is so a radio wave is transmitted to detect objects.  Then duration of the time until the radio wave is set.  This occurs by using the pulseIn function, which is a special function that listens for the wave to return.  This is set to the echo pin.  Then the distance is calculated using a special function of dividing the duration by 2.This happens because the distance the wave has traveled is actually double than how far away the object is since it is sent, deflects at an object then returns.  Then this number is multiplied by 29.1 making the number be in cm.  This gives you the distance of how far away an object is. 

***

## Self Driving Button
![](https://github.com/collingardner/RoverProject/blob/master/Pictures/SelfDrive.PNG?raw=true)

The below was for the bluetooth buttons.  The control example provided the if statement with the packetbuffer as a conditional.  With these, the button number and if it was pressed or not were able to be saved as integers and booleans respectively.  I then added a series of conditionals to make the actions happen with each of the button presses.  The first button that had to be checked for was button 3.  Button 3 lets the user control if the vehicle is self driving or not.  When pressed the rover goes into self driving mode.  Then a boolean called self driving is initialized as true.  Then a while loop is used, with the boolean of as a conditional.    

***

## Speed Control Buttons
![](https://github.com/collingardner/RoverProject/blob/master/Pictures/SpeedControl.PNG?raw=true)

Above is the code for the bluetooth button presses that control the rover's speed. After the if for button 3, there is else if's for buttons 1 and 2.  These buttons will change the variables leftspeed and right speed between 200 and 255.  If the user presses button 1, the rover's speed is in low mode.  It will stay in that mode until button 2 is pressed which returns the rover's speed to high, which is 255.  The rover's speed is initialized as high at the start of the program.  

***

## Movement Control Buttons
![](https://github.com/collingardner/RoverProject/blob/master/Pictures/TravelingButtons.PNG?raw=true)

Above is the code for the bluetooth directional buttons.  Button 5 is the up arrow that calls the forward function with both the left and right speed being parameters. Button 7 is the left arrow that calls the turnLeft function.  Button 8 is right arrow key that calls the turnRight function.  Button 6 is the down arrow that calls the reverse function.  If no buttons are pressed then the stop function is called. This just leaves the rover at rest if no buttons are pressed, and it has not been initiated into self driving mode. 

***

# The Results
I was able to successfully make a bluetooth controlled rover that had a mode where it could self drive itself.  It was controlled by Adafruit's IOS app.  The self driven only was able to go straight, but I used the ultrasonic sensor to detect collisions and stop the rover before a collision happened. The user would then be notified via message over the app and regains control of the vehicle.  Overall, in the future I would like to improve the self driving mode to be able to turn and navigate around objects on its own. [Here](https://www.youtube.com/watch?v=nY1A0fjwI1Q) is the video of the project. 

***

# Sources
The [controller.ino](https://github.com/collingardner/RoverProject/blob/master/OriginalLibaries/controller.ino) code example was borrowed from [Adafruit's](https://learn.adafruit.com/introducing-the-adafruit-bluefruit-le-uart-friend/controller) website.  This determined what button presses where occurring from the Adafruit IOS app. Accessed on March 11th 2017.

The [BasicRoverCode.ino](https://github.com/collingardner/RoverProject/blob/master/OriginalLibaries/BasicRoverCode.ino) code came from the [DF RobotShop](http://www.robotshop.com/media/files/pdf/dfrobotshop-rover-shield-user-guide.pdf) rover shied instruction set.  This just consisted of the Rover being able to drive forward at a constant speed.  Accessed on March 4th 2017.

The [ultrasonic.ino]( https://github.com/collingardner/RoverProject/blob/master/OriginalLibaries/ultrasonic.ino) sensor code was from [Arduino's](http://playground.arduino.cc/Main/UltrasonicSensor) NewPing library.  This calculates how far away an object is. Accessed on March 10th 2017.

***

***
