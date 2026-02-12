At the bottom are the **configuration files** (YAML), which define the data required by the application. These files are imported and read inside the Python modules **appfunc.py** and **appdata.py**, where the project variables are generated, configured and imported to the application engine (the apps group).

The UI files are designed in QtDesigner using PyQt5 and, through **Qt.py**, are translated according to the operating system language. 

Each UI file is paired with a corresponding Python module that contains its commands, functions and most importantly, a class. Each module defines a class responsible for loading and managing its associated UI.
 
The classes are organized hierarchically in the following order (from base to top). arUtil is the base parent class. arScene, which is responsible for creating a new scene, is a child of arUtil. The other children of arUtil follow this structure: arType → parent of arFiles → parent of arAsset.

stylesheet.py defines the UI appearance.

**create_scene.bat** creates and opens an empty DCC scene.

**start_DCC.bat** opens an existing DCC scene. If the scene is opened in Maya, a shelf is automatically created by reading custom_shelf.py. For this to work, the contents of userSetup.py must be copied into the Maya userSetup.py directory.

**desktop_app.bat** launches the desktop application.

<img width="840" height="1200" alt="app_structure" src="https://github.com/user-attachments/assets/a21f82c5-4673-44a0-aa28-4bd38f4091fc" />





