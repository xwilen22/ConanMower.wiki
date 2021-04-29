

## Table of Contents
* [Encoder.h](https://github.com/xwilen22/ConanMower/wiki/Mower#Encoderh)
* [Heartbeat.h](https://github.com/xwilen22/ConanMower/wiki/Mower#Hearbeath)
* [LedRing.h](https://github.com/xwilen22/ConanMower/wiki/Mower#LedRingh)
* [Motor.h](https://github.com/xwilen22/ConanMower/wiki/Mower#Motorh)
* [ManualControl](https://github.com/xwilen22/ConanMower/wiki/Mower#ManualControlh)

***


# Pics
![](https://i.ibb.co/TK7DnhH/mower-state-machine.png)

![](https://i.ibb.co/CbqL7fN/mower-flowchart.png)
***
# Mower

## Encoder.h

### Class: Encoder
This class keeps track of the motors movement.
#### Constructor: ```Encoder()```
This constructor resets the motors position.
#### Function: ```void addPulseLeft()```
This function adds a pulse to the left motor counter.
#### Function: ```void subtractPulseLeft()```
This function removes a pulse from the left motor counter.
#### Function: ```void addPulseRight()```
This function adds a pulse to the right motor counter.
#### Function: ```void subtractPulseRight()```
This function removes a pulse from the right motor counter.
#### Function: ```void startMeasureLeft()```
This function resets the left motor counter.
#### Function: ```void startMeasureRight()```
This function resets the right motor counter.
#### Function: ```long getDistanceLeft()```
This function returns the distance the left motor has traveled.
#### Function: ```long getDistanceRight()```
This function returns the distance the right motor has traveled.
#### Function: ```int getAngleLeft()```
This function returns the absolute unit of the angled turned.

***
## Heartbeat.h
### Class: Heartbeat
This class controls if the vehicle is connected with Bluetooth or not.
#### Constructor: ```Heartbeat(int timeout)```
The constructor initiates how long time there will be before the mower timeout.
#### Function: ```void beat()```
This function saves the time since last beat.
#### Function: ```bool isTimeout()```
This function returns true if there's too long since the last beat.

***
## LedRing.h
### Class: LedRing
This class controls the led ring ontop of the vehicle.
#### Constructor: ```LedRing(MeRGBLed* led)```
This constructor initiates the led pin and gets the number of LEDs from the MeRGBLed class object.
#### Function: ```void colorLoop(int r,int g,int b)```
This function makes a color loop from the RBG inputs.
#### Function: ```void fullCircle(int r,int g,int b)```
This function colors the whole circle with the RGB inputs.
#### Function: ```void startUpBlink(int r,int g,int b)```

***
## Motor.h
### Class: Motor
This class controls the motors.
#### Constructor: ```Motor(int pwmMotor1, int dir_M1_1, int dir_M1_2, int pwmMotor2, int dir_M2_1, int dir_M2_2)```
This initiate the motors.
#### Function: ```void break()```
This function stop the engine.
#### Function: ```void moveSpeed(int moveSpeed)```
This function sets the motorspeed from the input(0-255).
#### Function: ```void turnLeft(int moveSpeed)```
This function turn the vehicle left.
#### Function: ```void turnRight(int moveSpeed)```
This function turn the vehicle right.
#### Function: ```int turnAngle(int minAngle,int maxAngle)```
This function returns a random angle between the inputs minAngle & maxAngle.

***
## ManualControl.h
This file controls Bluetooth and Serial communication.
#### struct Commands
- type: unsigned char
- command: unsigned char
- heartBeat: bool

This struct is used to keep check on the BT commands
#### Function: ```void readBT(struct Commands *command, MeBluetooth *bluetooth)``` 
This function reads the BT module and handles the inputs with the struct Commands.
#### Function: ```void sendToRbp(MeSerial *piSerial, boolean turnLeft, int degree, uint16_t distance, boolean obstacle)```
This function sends relative data to the raspberry pi.
