The purpose of this app is to create a pipeline for the distribution of digital products to be sold on marketplaces.
Its creation proved necessary to reduce production times by automating repetitive tasks, thereby guaranteeing artists maximum creative freedom without interruptions or slowdowns.

There are three different types of projects available for creation, environment, props, 3D scans and characters.
They differ in the software used, for instance, not all of them will need a Reality Scan folder for photogrammetry.

At the project creation a code will be added containing unique info about the project:  the project type, the year, project number

Project type: 
* E for environments
* P for props
* C for characters
* S for 3D scans

For instance E_25_003__Sense_and_sensibility


Three different but related systems for managing directory trees:
*  FilesDirectoryManager            --> contains the files that makes the assets
*  UnrealEngineDirectoriesManager   --> contains the assets exported from files (eg: in fbx, png)
*  CgTraderDirectoryManager         --> contains the final assets after "publish" confirmation of the assets in UnrealEngineDirectories (uassets and fbx, for Unreal Engine or static render ends)

in short:  Files Directory   -->   Unreal Engine Directory (with manual import in engine)   -->   CgTrader Directory (files to sell on marketplace)