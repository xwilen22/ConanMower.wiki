

## Table of Contents
* [Mower](https://github.com/xwilen22/ConanMower/wiki/Mower#Mower)
* [Class: Encoder](https://github.com/xwilen22/ConanMower/wiki/Mower#Class-Encoder)
* [Heartbeat](https://github.com/xwilen22/ConanMower/wiki/Mower#Class-Heartbeat)
* [LedRing](https://github.com/xwilen22/ConanMower/wiki/Mower#Class-LedRing)
* [Motor](https://github.com/xwilen22/ConanMower/wiki/Mower#Class-Motor)
* [ManualControl](https://github.com/xwilen22/ConanMower/wiki/Mower#ManualControlh)


## Pics
![](https://i.ibb.co/TK7DnhH/mower-state-machine.png)

![](https://i.ibb.co/CbqL7fN/mower-flowchart.png)
***
# Mower

## Encoder.h

### Class: Encoder

#### Constructor: Encoder();

#### Function: void addPulseLeft();

#### Function: void subtractPulseLeft();

#### Function: void addPulseRight();

#### Function: void subtractPulseRight();

#### Function: void startMeasureLeft();

#### Function: void startMeasureRight();

#### Function: long getDistanceLeft();

#### Function: long getDistanceRight();

#### Function: int getAngleLeft();

***
## Heartbeat.h
### Class: Heartbeat
#### Constructor: Heartbeat(int timeout);
#### Function: void activate();
#### Function: void deactive();
#### Function: void beat();
#### Function: bool isTimeout();

***
## LedRing.h
### Class: LedRing
#### Constructor: LedRing(MeRGBLed* led);
#### Function: void colorLoop(int r,int g,int b);
#### Function: void fullCircle(int r,int g,int b);
#### Function: void startUpBlink(int r,int g,int b);

***
# Motor.h
## Class: Motor
#### Constructor: Motor(int pwmMotor1, int dir_M1_1, int dir_M1_2, int pwmMotor2, int dir_M2_1, int dir_M2_2);
#### Function: void break();
#### Function: void moveSpeed(int moveSpeed);
#### Function: void turnLeft(int moveSpeed);
#### Function: void turnRight(int moveSpeed);
#### Function: int turnAngle(int minAngle,int maxAngle);

***
## ManualControl.h
#### struct Commands
- type: unsigned char
- command: unsigned char
- heartBeat: bool
#### Function:void readBT(struct Commands *command, MeBluetooth *bluetooth) 
#### Function: void sendToRbp
