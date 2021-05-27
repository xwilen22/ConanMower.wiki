# Table of Contents
* [UI/UX (Frontend)](https://github.com/xwilen22/ConanMower/wiki/App#uiux-frontend)
* [ViewModels](https://github.com/xwilen22/ConanMower/wiki/App#viewmodels)
* [Bluetooth (Comm w/ Arduino)](https://github.com/xwilen22/ConanMower/wiki/App#bluetooth-comm-w-arduino)
* [Database/Firestore](https://github.com/xwilen22/ConanMower/wiki/App#databasefirestore)

# UI/UX (Frontend)
```diff
This part handles the following low-level requirements: 
+ UI/UX Design
```
![UI/UX Mockup](https://i.ibb.co/S5MJBr1/Conan-Mockup.png)
## AutoFragment.kt
Fragment for automatic driving of the mower

**ViewModel: [DataBaseViewModel](https://github.com/xwilen22/ConanMower/wiki/App#databaseviewmodelkt)**

### Method: ```setUpNavigationButtons()```
Sets up the navigation by referencing the navigation graph

### Method: ```playAnimationSequence()```
Plays sequence of animation depending on detected object. Calls playMowerAnimation() to play specific animation.

### Method: ```playMowerAnimation()```
Plays specific animation.

## ManualFragment.kt
```diff
This module handles the following low-level requirements: 
+ Send driving instruction to Mower
```

**ViewModel: [BluetoothViewModel](https://github.com/xwilen22/ConanMower/wiki/App#bluetoothviewmodelkt)**

### Method: ```setUpNavigationButtons()```
Sets up the navigation by referencing the navigation graph

### Method: ```setUpBluetoothButton()```
Sets up the Bluetooth button by referencing the XML id bt_connect.
When pressing button app tries to reconnect to bluetooth.

### Method: ```setUpDriveButtons()```
Sets up the Bluetooth button by referencing the XML id forward_button, reverse_button, left_button, right_button.
When pressing buttons app sends drive instructions to mower via Bluetooth.

### Method: ```changeBluetoothConnectionUi()```
Updates UI to indicated if bluetooth is found, not found, or searching.
It references XML id anim_bt and bt_indicator.

### Method: ```connectIfNotConnected()```
Tries to connect to Bluetooth if not currently connected.

### Method: ```checkIfBluetoothLESupported()```
Checks if Bluetooth LE is supporeted, if user gets notifed and then gets popped back to previous fragment.

## PathFragment.kt
Fragment for choosing which session to show the traveled path for.

**ViewModel: [DataBaseViewModel](https://github.com/xwilen22/ConanMower/wiki/App#databaseviewmodelkt)**

### Method: ```setUpNavigationButtons()```
Sets up the navigation by referencing the navigation graph

### Method: ```initiateSessionSpinner()```
Sets up the spinner and populate it with the sessions from the database

***

# ViewModels
ViewModels are used to connect application backend with frontend

## BluetoothViewModel.kt
ViewModel for listening to bluetooth changes and communicate these changes to the frontend.

### Method: ```tryToConnectBluetoothToArduino()```
Tries connects to bluetooth and communicate success status to frontend.

### Method: ```setDirectionOnAction()```
Set direction depending on action in order to drive the mower.

## DatabaseViewModel.kt
ViewModel for listening to database changes and communicate these changes to the frontend.

### Method: ```initListenForObstacles()```
Init a childEventListener object that listens for obstacle data from database. 

**onChildAdded()**
New child has been added, notify frontend if listener is connected

**onCancelled()**
when it cannot read from database because of some type of error.

### Method: ```startListenForObstacles()```
Connects the obstacle listener to the frontend.

### Method: ```stopListenForObstacles()```
Disconnects the obstacle listener from the frontend.

### Method: ```readDataFromRealtimeDatabase()```
valueEventListener object that listens for data from database.

**onDataChange(data)**
if data exist it puts data into a global list, data changes every time new data comes into database. 

**onCancelled(DatabaseError)**
when it cannot read from database because of some type of error.

***
# Bluetooth (Comm w/ Arduino)

## BluetoothConnectionHandler.kt
```diff
This module handles the following low-level requirements: 
+ Bluetooth
```

### Method: ```startDiscovery()```
Discovers other bluetooth devices and cancels the discovery after 20 seconds if bluetooth connection has not been established.

### Method: ```initiateBluetoothConnectionToArduino()```
Loops through previously paired devices and checks if the arduino is among them. If it is, the connectBluetoothToArduino() function is called which tries to establish a bluetooth connection to the arduino. If the arduino is not among previously paired devices, then the startDiscovery() function is called.

### Method: ```connectBluetoothToArduino()```
Tries to establish bluetooth connection to the arduino.

### Method: ```gattCallback()```
A callback function which is passed as an argument when establishing a bluetooth connection to the arduino. This function handles connection-state changes such as successfully connected to another bluetooth device, disconnected from a bluetooth device and other errors.

### Method: ```writeCharacteristic()```
Responsible for sending data via bluetooth to the connected device.

### Method: ```directionButtonPressed()```
Responsible for passing the appropriate data to the writeCharacteristics() function based on the argument it recieves. The data passed regards driving commands for the mower.

### Method: ```initiateManualMowerControl()```
Responsible for passing data to the writeCharacteristics() function regarding manually controlling the mower.

### Method: ```initiateAutoMowerControl```
Responsible for passing data to the writeCharacteristics() function regarding stopping manually controlling the mower.

### Method: ```initiateHearbeatToArduino()```
Calls the sendHeartbeatToArduino() function one time and then creates a new background thread which is responsible for calling the sendHeartbeatToArduino() function every 5 seconds as long as we have a bluetooth connection.

### Method: ```sendHeartbeatToArduino()```
Responsible for passing data to the writeCharacteristics() function regarding heartbeat.

## BluetoothReceiver.kt

### Method: ```onReceive()```
Responsible for handling state-changes in the bluetooth adapter such as if the bluetooth adapter is turned off and if a new bluetooth device has been found when the startDiscovery() function has been called on the bluetooth adapter.

### Method: ```promptUserToEnableBluetooth()```
Responsible for prompting the user to turn on bluetooth on the device.

### 

***
# Database/Firestore
## DatabaseViewModel.kt
```diff
This part handles the following low-level requirements: 
+ Retrieve data from Firebase
```
### Method: ```initListenForObstacles()```
TODO
### Method: ```startListenForObstacles()```
TODO
### Method: ```stopListenForObstacles()```
TODO
### Method: ```readDataFromRealtimeDatabase()```
Responsible for fetching the latest driving sessions(max 5) from the database and then listen for relevant changes in the database.

---

## TraveledPath.kt
### TraveledPath
Data class that contains all of the attributes of driving in a direction. The data attributes are:
* endTime: String - Timestamp when the direction was ended
* currentAngle: Int  - The current relative angle of the mower
* StoppedByObstacle: Int - Did the mower change direction because of the border (true) or an obstacle (false)
* traveledDistance: Int - How many centimeters the Mower have traveled from the start of its direction until the end

### TraveledPathSession
Data class that contains a list of all driven directions which forms a "session". The data attributes are:
* sessionName: String - Unique session name (from database)
* traveledPaths: MutableList<TraveledPath> - A list of all driven directions (in this session) and related attributes

### Coordinates
Data class that contains the X and Y coordinates of when a new driving direction is initiated. The data attributes are:
* xCoordinate: Float
* yCoordinate: Float