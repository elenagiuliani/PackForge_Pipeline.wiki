In arAsset.py everything comes together.

**Parent class**: arFiles

***

`self.instances = [(self.wgLoadArch, 'architectural'), (self.wgLoadProps, 'props'), (self.wgLoadLamps, 'lamps')]`

self.instances is the list that guarantees uniqueness of each section of the env_categories (Architectural, Props and Lamps).

It contains an instance object for each tab of "tabWidget".






When looping through the list and calling the respective attribute it is possible to not mixing the results founded.

Example: 

<img width="634" height="52" alt="self instances_loop" src="https://github.com/user-attachments/assets/84ce9ef2-da31-4160-a628-3e56bb19aa1f" />

display_scenes is the function that looks inside the "scenes" folder and finds the .ma files (with .listdir).
It then creates an instance object of arAsset for each .ma file with the respective scene name and screenshot.

Without the loop the user would find the same scenes in each tab, architectural, props and lamps.


***


Environment projects are divided in three parts to follow the Unreal Engine folders management logic where assets can be divided in modular architectural props for buildings, props for furniture and objects that give life to the environment and the source of light, the lamps.

> Architectural assets can be blueprints that have their component assets sharing a master blueprint containing the logic for player interactions.
For instance, BP_Door_Master or BP_Window_Master for opening/closing doors or windows.

> The same applies for Props and Lamps, where for instance is needed a BP_Lamps_Master for letting the player interact with the lighting in the scene.





## Functions
### Signals
* press_btnOpenLastVersionScene
* press_btnOpenFilesFolder
* press_btnAddScene


### UI
* display_scenes
* display_blueprints
* _press_Blueprint
* display_assets
* display_screenshot
* set_icon_btnSoftwareFirstOpen
* set_state_listDepartments
* set_ui_when_project_created
* check_if_scene_files
* change_stkFiles_page_at_press_item_listDepartments

