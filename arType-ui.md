<div align="center">
<img width="660" height="572" alt="arType_ui" src="https://github.com/user-attachments/assets/3d3a5172-34e4-43d9-91de-03f51f83bc95" />

</div>

**Parent class**: arUtil

**Child class**: arType


arType provides the buttons, tabs, edit lines for the three app areas:
* Main
* Manage projects
* Create project


When the btnManageProjects button is clicked the unnecessary ui components are hidden and the necessary components are showed.

When clicking btnBack (on the top left of arUtil) the unnecessary components for Main are hidden and the necessary components are showed.

Same process when clicking on btnCreateProject.

Functions used:
* show() / hide()
* setText()
* setEnabled()


***
tabWidget is used for displaying the projects in the "Manage project" section and for displaying the env_categories in the main section.

It only change the name of the tabs from:

`Environment, Props, 3Dscans, Characters`

to:

`Architectural, Props, Lamps`


https://github.com/user-attachments/assets/64411ecc-0900-43b5-b1cc-15d84ed31ea5

