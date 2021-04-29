![](https://i.ibb.co/G9XSJ3t/Blank-diagram-Algorithm-flowchart-example.png)

![](https://i.ibb.co/41D2vV6/Blank-diagram-Algorithm-flowchart-example-1.png)

## Mower

## Class: Encoder

#### Constructor: Encoder();

#### Function: void addPulseLeft();

#### Function: void subtractPulseLeft();

#### Function: void addPulseRight();

#### Function: void subtractPulseRight();

#### Function: void startMeasureLeft();

#### Function: void StartMeasureRight();

#### Function: long getDistanceLeft();

#### Function: long getDistanceRight();

#### Function: int getAngleLeft();



## Class: Heartbeat
#### Constructor: Heartbeat(int);
#### Function: void activate();
#### Function: void deactive();
#### Function: void beat();
#### Function: bool isTimeout();

## Class: LedRing
#### Constructor: LedRing(MeRGBLed*);
#### Function: void colorLoop(int,int,int);
#### Function: void fullCircle(int,int,int);
#### Function: void startUpBlink(int,int,int);

## Class: Motor
#### Constructor: Motor(int, int,int,int,int,int);
#### Function: void break();
#### Function: void moveSpeed(int);
#### Function: void turnLeft(int);
#### Function: void turnRight(int);
#### Function: int turnAngle(int,int);

## Class: manualControl