### [config/projects]

* project.yml - main path for the projects and projects settings

### variables that update through clicked buttons
When the user interacts with the buttons in the "manage projects" and "crate projects" they trigger the variables change.
variables that change in the yaml file
* project_root
* loaded_project
* files_name
* marketplace_name


### variables that auto-update at user interaction

This variable changes every time the user click on a different tab from the ui file arType.

It guarantees the responsiveness of the ui.

* selected_tab


### fixed variables
* project_types
* env_categories  (the three areas the Environment projects are divided in)
* folders_ue


### nested dictionary
* files naming

divided in department name (eg: texturing) and department extension (eg: text).


**files_naming["department"]["department"]**

The folder for the Maya project -->  Laapartment_model_project

For the .ma file                --> Laapartment_model_v001


**files_naming["department"]["extension"]**

Architectural > maya > modeling


