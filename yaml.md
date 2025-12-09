
<img width="1621" height="465" alt="yaml_in_pipeline" src="https://github.com/user-attachments/assets/2e1cc9b0-aa96-4627-b20b-93b9f08b044c" />

Above: this is how the yaml is used and the app stores the data inserted by the user, keeping the app updated

***

Yaml configuration files are used to store the user's choice, as the current loaded project and to store unique project data not retrievable from the project folders or files.

The ruamel.yaml package is used to read the yaml and write on specific lines, keeping the file up to date and organized.

Constant variables are stored in appfunc.py and are read by the modules in app/library/apps.

However the variables that update when the user interacts with the ui can be read and overwritten with the new value directly inside the function. For instance, see arType.press_btnChangeRootPath.