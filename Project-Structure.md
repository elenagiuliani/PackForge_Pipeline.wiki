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

<img width="111" height="112" alt="props_screen_folders" src="https://github.com/user-attachments/assets/75a85c60-3e37-41c8-a16e-faefca434844" />


*  files:

      contains the files that makes the assets (Maya, Adobe 3D Painter)`
*  UE:


      `contains the assets exported from files that are imported manually into the Unreal Engine project (eg: in fbx, png)`
*  cgtrader:

      `contains the final assets copied and pasted from the Unreal Engine project (uassets from Unreal) and from files (for static renders) `
      

in short:
for game engine assets:   
        
* `Files   -->   Unreal Engine (with manual import in engine)   -->   CgTrader  (uassets)`

for static render assets:   
      
* `Files   -->   CgTrader  (fbx)`

***
However, while the cgtrader directories are the same for types Environment and the other types, for files and UE it's a different story.

## "Files" tree directories
For Environment the directories develop in three branches, Architectural, Props and Lamps. This provides the artist with a logical division between drastically different types of assets. The artist will not have a Maya file filled with all the assets of one environment, but rather a more manageable scene to work on with a limited and reasonable amount of assets. Furthermore, this provides an initial logical division for uv unwrapping, material sets and the subsequent addition of rigs or interactions in Unreal.

<img width="800" height="645" alt="1" src="https://github.com/user-attachments/assets/fb994852-22b1-4b24-847a-4564e25879e8" />

## "UE" tree directories
<img width="800" height="645" alt="2" src="https://github.com/user-attachments/assets/f32b8598-c8aa-4446-8587-34b0ec74ed7d" />

## "cgtrader" tree directories
<img width="800" height="645" alt="Differences of the files folder between Props and Environment project types (1)" src="https://github.com/user-attachments/assets/813e813e-0b45-4643-bccd-4e7658b8fff9" />



