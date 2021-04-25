# UI/UX (Frontend)
![UI/UX Mockup](https://i.ibb.co/S5MJBr1/Conan-Mockup.png)
## AutoFragment.kt
Fragment for automatic driving of the mower

### setUpNavigationButtons()
Sets up the navigation by referencing the navigation graph

## ManualFragment.kt
Fragment for driving the mower manually

### setUpNavigationButtons()
Sets up the navigation by referencing the navigation graph

## PathFragment.kt

### setUpNavigationButtons()
Sets up the navigation by referencing the navigation graph

***
# Blueetooth (Comm w/ Arduino)

## BluetoothConnectionHandler.kt

### startDiscovery()
Discovers other bluetooth devices and cancels the discovery after 20 seconds if bluetooth connection has not been established.

### initiateBluetoothConnectionToArduino()
Loops through previously paired devices and checks if the arduino is among them. If it is, the connectBluetoothToArduino() function is called which tries to establish a bluetooth connection to the arduino. If the arduino is not among previously paired devices, then the startDiscovery() function is called.

### connectBluetoothToArduino()
Tries to establish bluetooth connection to the arduino.

### gattCallback()
A callback function which is passed as an argument when establishing a bluetooth connection to the arduino. This function handles connection-state changes such as successfully connected to another bluetooth device, disconnected from a bluetooth device and other errors.

### writeCharacteristic()
Responsible for sending data via bluetooth to the connected device.

### directionButtonPressed()
Responsible for passing the appropriate data to the writeCharacteristics() function based on the argument it recieves. The data passed regards driving commands for the mower.

### initiateManualMowerControl()
Responsible for passing data to the writeCharacteristics() function regarding manually controlling the mower.

### initiateAutoMowerControl
Responsible for passing data to the writeCharacteristics() function regarding stopping manually controlling the mower.

### initiateHearbeatToArduino()
Calls the sendHeartbeatToArduino() function one time and then creates a new background thread which is responsible for calling the sendHeartbeatToArduino() function every 5 seconds as long as we have a bluetooth connection.

### sendHeartbeatToArduino()
Responsible for passing data to the writeCharacteristics() function regarding heartbeat.

## BluetoothReceiver.kt

### onReceive()
Responsible for handling state-changes in the bluetooth adapter such as if the bluetooth adapter is turned off and if a new bluetooth device has been found when the startDiscovery() function has been called on the bluetooth adapter.

### promptUserToEnableBluetooth()
Responsible for prompting the user to turn on bluetooth on the device.

### 

***
# Database/Firestore 
## Class #1
--- insert functions here ---

### Function #1
--- insert text here ---