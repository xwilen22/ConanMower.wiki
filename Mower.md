

## Table of Contents
* [Figures](https://github.com/xwilen22/ConanMower/wiki/Mower#Figures)
* [Encoder.h](https://github.com/xwilen22/ConanMower/wiki/Mower#Encoderh)
* [Heartbeat.h](https://github.com/xwilen22/ConanMower/wiki/Mower#Hearbeath)
* [LedRing.h](https://github.com/xwilen22/ConanMower/wiki/Mower#LedRingh)
* [Motor.h](https://github.com/xwilen22/ConanMower/wiki/Mower#Motorh)
* [ManualControl.h](https://github.com/xwilen22/ConanMower/wiki/Mower#ManualControlh)

***

# Figures
![](https://i.ibb.co/TK7DnhH/mower-state-machine.png)

<img width="50%" alt="portfolio_view" src="https://i.ibb.co/TK7DnhH/mower-state-machine.png">

![](https://i.ibb.co/CbqL7fN/mower-flowchart.png)
***
# Mower

## Encoder.h

### Class: Encoder
This class keeps track of the motors movement.
#### Constructor: ```Encoder()```
This constructor resets the motors position.
#### Method: ```void addPulseLeft()```
This method adds a pulse to the left motor counter.
#### Method: ```void subtractPulseLeft()```
This method removes a pulse from the left motor counter.
#### Method: ```void addPulseRight()```
This method adds a pulse to the right motor counter.
#### Method: ```void subtractPulseRight()```
This method removes a pulse from the right motor counter.
#### Method: ```void startMeasureLeft()```
This method resets the left motor counter.
#### Method: ```void startMeasureRight()```
This method resets the right motor counter.
#### Method: ```long getDistanceLeft()```
This method returns the distance the left motor has traveled.
#### Method: ```long getDistanceRight()```
This method returns the distance the right motor has traveled.
#### Method: ```int getAngleLeft()```
This method returns the absolute unit of the angled turned.
#### Method: ```int getAngleRight()```
This method returns the absolute unit of the angled turned.
***
## Heartbeat.h
### Class: Heartbeat
This class controls if the vehicle is connected with Bluetooth or not.
#### Constructor: ```Heartbeat(int timeout)```
The constructor initiates how long time there will be before the mower timeout.
#### Method: ```void beat()```
This method saves the time since last beat.
#### Method: ```bool isTimeout()```
This method returns true if there's too long since the last beat.

***
## LedRing.h
### Class: LedRing
This class controls the led ring ontop of the vehicle.
#### Constructor: ```LedRing(MeRGBLed* led)```
This constructor initiates the led pin and gets the number of LEDs from the MeRGBLed class object.
#### Method: ```void colorLoop(int r,int g,int b)```
This method makes a color loop from the RBG inputs.
#### Method: ```void fullCircle(int r,int g,int b)```
This method colors the whole circle with the RGB inputs.
#### Method: ```void startUpBlink(int r,int g,int b)```

***
## Motor.h
### Class: Motor
This class controls the motors.
#### Constructor: ```Motor(int pwmMotor1, int dir_M1_1, int dir_M1_2, int pwmMotor2, int dir_M2_1, int dir_M2_2)```
This initiate the motors.
#### Method: ```void break()```
This method stop the engine.
#### Method: ```void moveSpeed(int moveSpeed)```
This method sets the motorspeed from the input(0-255).
#### Method: ```void turnLeft(int moveSpeed)```
This method turn the vehicle left.
#### Method: ```void turnRight(int moveSpeed)```
This method turn the vehicle right.
#### Method: ```int turnAngle(int minAngle,int maxAngle)```
This method returns a random angle between the inputs minAngle & maxAngle.

***
## ManualControl.h
This file controls Bluetooth and Serial communication.
#### struct Commands
- type: unsigned char
- command: unsigned char
- heartBeat: bool

This struct is used to keep check on the BT commands
#### Method: ```void readBT(struct Commands *command, MeBluetooth *bluetooth)``` 
This method reads the BT module and handles the inputs with the struct Commands.
#### Method: ```void sendToRbp(MeSerial *piSerial, boolean turnLeft, int degree, uint16_t distance, boolean obstacle)```
This method sends relative data to the raspberry pi.
