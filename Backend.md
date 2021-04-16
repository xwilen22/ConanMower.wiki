The backend ends the back

## Database
Consists only of one entity.
### TravelledPath
Represents the travelled path.


![ER-Diagram for Mower database](https://i.ibb.co/ZLysV2q/Conan-Mower-DBDocument.png)

**EndTime** Timestamp when the path was ended.

**CurrentAngle** The current relative angle of the mower.

**TavelledDistance** How many meters(?) the Mower have travelled from the start of its path until the end.

**EndedByBorder** Did the mower change direction because of the border (true) or because of a obstacle (false).


## firebaseClient.py
Handles everything related to the database
### Class: TraveledPathSettings
This class is used as a setup-class to store attributes connecting to the TraveledPath document in the Cloud Firestore database. 

#### Method: Constructor
The constructor provides the collection and document names to the attributes.
#### Method: getCollectionName
Fetches the name of the TraveledPaths collection used in the database. This collection contains the document "TraveledPath".
#### Method: getDocumentName
Fetches the name of the TraveledPath document used in the database. This is where the data is found.


