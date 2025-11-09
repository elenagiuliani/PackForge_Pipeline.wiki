## Project types
There are four different types of projects available for creation, environment, props, 3D scans and characters.
They differ in the software used, for instance, not all of them will need a Reality Scan folder for photogrammetry.

At the project creation a code will be assigned providing a unique id for the project:  the project type, the year, project number

Project type: 
* E for environments
* P for props
* C for characters
* S for 3D scans

For instance:  E_25_003__Sense_and_sensibility


## Folder Structure
At the project creation three folders are created, files, UE and cgtrader.

*  files:

      contains the files that makes the assets (Maya, Adobe 3D Painter)
*  UE:

      contains the assets exported from files that are imported manually into the Unreal Engine project (eg: in fbx, png)
*  cgtrader:

      contains the final assets copied and pasted from the Unreal Engine project (uassets from Unreal) and from files (for static renders) 
      

in short:
for game engine assets:   
        
* **Files   -->   Unreal Engine (with manual import in engine)   -->   CgTrader  (uassets)**

for static render assets:   
      
* **Files   -->   CgTrader  (fbx)**

***
However, while the cgtrader directories are the same for types Environment and the other types, for files and UE it's a different story.

## "Files" tree directories


