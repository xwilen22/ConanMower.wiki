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