

## Table of Contents
* [Figures](https://github.com/xwilen22/ConanMower/wiki/Mower#Figures)
* [MotorEncoder.h](https://github.com/xwilen22/ConanMower/wiki/Mower#motorEncoderh)
* [Heartbeat.h](https://github.com/xwilen22/ConanMower/wiki/Mower#Heartbeath)
* [LedRing.h](https://github.com/xwilen22/ConanMower/wiki/Mower#LedRingh)
* [Motor.h](https://github.com/xwilen22/ConanMower/wiki/Mower#Motorh)
* [CommunicationControl.h](https://github.com/xwilen22/ConanMower/wiki/Mower#CommunicationControlh)
* [mower.ino](https://github.com/xwilen22/ConanMower/wiki/Mower#mowerino)

***

# Figures
<img width="70%" alt="" src="https://i.ibb.co/TK7DnhH/mower-state-machine.png">


<img width="70%" alt="" src="https://i.ibb.co/rFSz57b/Blank-diagram-Algorithm-flowchart-example-1.png">

***
# Mower

## motorEncoder.h

### Class: motorEncoder
This class keeps track of the motors movement.
```diff
This class handles the following low-level requirements: 
+ Self-driving
```
#### Constructor: ```motorEncoder()```
This constructor resets the motors position.
#### Method: ```void addPulseLeft()```
This method adds a pulse to the left motor counter.
#### Method: ```void subtractPulseLeft()```
This method removes a pulse from the left motor counter.
#### Method: ```void addPulseRight()```
This method adds a pulse to the right motor counter.
#### Method: ```void subtractPulseRight()```
This method removes a pulse from the right motor counter.
#### Method: ```void startMeasuring()```
This method reset the pulses.
#### Method: ```int getDistance()```
This method returns the distance driven since "startMeasuring" was called.
#### Method: ```int getAngle()```
This method returns the angle turned since "startMeasuring" was called.

***
## Heartbeat.h
### Class: Heartbeat
This class controls if the vehicle is connected with Bluetooth or not.
```diff
This class handles the following low-level requirements: 
+ Bluetooth
```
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
```diff
This class handles the following low-level requirements: 
+ Bluetooth
+ Self-driving
```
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
```diff
This class handles the following low-level requirements: 
+ Self-driving
```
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
## CommunicationControl.h
This file controls Bluetooth and Serial communication.
```diff
This file handles the following low-level requirements: 
+ Bluetooth
+ Send data to RPI
+ Receive commands of user driving
+ Path history
```
#### struct Commands
- type: unsigned char
- command: unsigned char
- heartBeat: bool

This struct is used to keep check on the BT commands
#### Method: ```void readBT(struct Commands *command, MeBluetooth *bluetooth)``` 
This method reads the BT module and handles the inputs with the struct Commands.
#### Method: ```void sendToRbp(MeSerial *piSerial, boolean turnLeft, int degree, uint16_t distance, boolean obstacle)```
This method sends relative data to the raspberry pi.

*** 
## mower.ino
This is the main file where everything is connected
### Method: ```void setState(Commands command)```
This method controls the changes between the states
### Method: ```void manualController(char command)``` 
This method uses the bt commands to manually control the mower
### Method: ```void autonomusStateMachine()``` 
This method operates the mower autonomous 