Purpose of the Backend is to parse positional data sent from the mower to a database accessible by the application. Additional task is to provide a graphical interface of the Mower path.

# Table of Contents
* [Database](https://github.com/xwilen22/ConanMower/wiki/Backend#database)
* [Mower > Backend](https://github.com/xwilen22/ConanMower/wiki/Backend#protocol-mower--backend)
* [Interface](https://github.com/xwilen22/ConanMower/wiki/Backend#interface)

***
# Database
Contains one entity which represents the traveled path of the Mower.
## TraveledPath
Represents the traveled path.

![ER-Diagram for Mower database](https://i.ibb.co/jTqbGSP/Traveled-Path-Diagram.png)

**EndTime** Timestamp when the path was ended.

**CurrentAngle** The current relative angle of the mower.

**TraveledDistance** How many centimeters the Mower have traveled from the start of its path until the end.

**EndedByBorder** Did the mower change direction because of the border (true) or because of a obstacle (false).

## data/traveledPath.py
```diff
This module handles the following low-level requirements: 
+ Send data to firebase
```

### Class: TraveledPathData

This class contains all of the attributes used to store data in the TraveledPath document in the database. The data attributes are:
- currentAngle: Int
- traveledDistance: Int
- stoppedByObstacle: Bool
- endTime: Datetime

#### Method: ```constructor (data, turnedLeft, angleChange, traveledDistance, stoppedByObstacle)```
The constructor assigns each attribute with the input parameters sent from the mower. The current date time is also generated here.

#### Method: ```overrideTimeStamp(dateTimeStamp)```
Override with the newly fetched datetime.

#### Method: ```overrideAngle(newAngle)```
Override with the newly fetched angle.

#### Method: ```getDictionary()```
This function returns a dictionary consisting of each attribute used in the traveled path document in the database.


## firebaseClient.py
```diff
This module handles the following low-level requirements: 
+ Send data to Firebase
+ Path History
```
Handles everything related to the database

### Class: FirebaseClient

This class handles the connection and each call to and from the database.

#### Method: ```constructor(collectionName)```
The constructor establishes a connection to the database and assigns an attribute for each document used from the database. Right now, it's just the TraveledPath document.

#### Method: ```insertItem(dataDict)```
This function is used to insert an item into the database.

#### Method: ````getSession(buffer)````
Returns a flag from the mower to check if the mower just started a new session.

#### Method: ````checkIfNewSession(session)````
This function checks if the mower just started a new session. If it did, a new session key is generated.

#### Method: ````getLatestSessionChildren()````
Retrieves the newest session event children from database

***
# Mower › Backend
How the Mower communicates with the Backend

## mowerSerialiser.py
```diff
This module handles the following low-level requirements: 
+ Mower --> Raspberry Pi - Convert data to correct format
+ Receive data from mower
```
Handles everything related to the serial port used in connection to the Arduino.

### Class: SerialConnection
This class sets up and handles a serial connection between the Raspberry PI and mower (Arduino).

#### Method: ```constructor(serialPortString)```
Creates the connection through a specified serial port.

#### Method: ```readByteToInt(nrOfBytes, endian)```
Reads the first value in the buffer and parse it to an integer. It returns an integer.

#### Method: ```getBytesOnRecieve()```
This method reads the data coming in from the arduino and returns it as a list.


## Protocol: Mower › Backend
```diff
This section handles the following low-level requirements: 
+ Mower --> RPI protocol
```
How data is defined and sent on communication between the Mower and the Backend

### Data
**Angle change**
* Size: 1 Byte + 1 Byte
1. Turned left - Boolean
2. Relative turn (Degrees) - Integer


**Traveled distance**
* Size: 2 Bytes
1. Distance (Centimeters) - Integer
2. -||-


**Stopped because of obstacle**
* Size: 1 Byte
1. Stopped because of obstacle - Integer

**Check if mower just started with SessionFlag**
* Size: 1 Byte
1. SessionFlag - Integer

### Order of data
**Angle - Distance - Stopped - SessionFlag**

***
# Interface
Graphical user interface. A web based interface containing a map visualizing the path of the Mower during autonomous mode. It uses Bottle as its engine.

## mapInterface.py
```diff
This module handles the following low-level requirements: 
+ Visualize Mower path
+ Path History
```
This file is the server running a website for the user to see a map of where the mower has been.

#### Method: ```getCurrentPoints()```
get latest session points from the database.

#### Method: ```getMinMaxPoints(allPoints)```
Get the min and max coordinates from the points in a session.

#### Method: ```getMapSizeTuple(allPoints)```
Get the points with the highest & lowest x/y values, and return an average size for the map as tuple.

#### Method: ```getMapCenterPoint(allPoints, height, width)```
Return centered coordinates of the map. 

#### Method: ```index()```
Runs when a user enters the home page. Renders the points and map to be correctly placed on the page.

#### Method: ```send_static(filename)```
When a call is made to a file in the public folder, that file is fetched.

## pathSession.py
```diff
This class handles the following low-level requirements: 
+ Visualize Mower path
+ Path History
```
This file is used to handle sessions. 

### Class: PathSession
This class handles one session with coordinates used in the map.

#### Method: ```constructor()```
Initialize required datatypes used to calculate the path.

#### Method: ```getFirstPoint()```
Returns an initial point.

#### Method: ```getPointByTraveledData(traveledPathData)```
This function calculates where the new point will be. Returns the new point.

## mowerMap.js
```diff
This script handles the following low-level requirements: 
+ Visualize Mower path
```
Javascript file that places points on the map in the user interface.

#### Method: ```placeAllPoints(pointList)```
Places the points on the map.

#### Method: ```getPointGraphic(xPosition, yPosition, isObstaclePoint)```
Get a point graphic from the SVG namespace.

#### Method: ```getMowerGraphic(xPosition, yPosition)```
Constructs a triangle to represent the mower.

#### Method: ```getStartGraphic(xPosition, yPosition)```
Get the start coordinate which is the dot in green.

## refreshUserPage.js
```diff
This script handles the following low-level requirements: 
+ Visualize Mower path
```
Javascript file used to refresh the page after a set time and display a loading indicator along with a countdown timer.

#### Method: ```refreshPageEvent(event)```
Function that refreshes the page every 6 seconds.

#### Method: ```removePointFromLoadingBar(loadingBarLists)```
Removes one bar from the graphical loading indicator.


