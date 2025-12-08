<div align="center">
<img width="625" height="433" alt="arType" src="https://github.com/user-attachments/assets/0cfa7a75-b77c-4e05-a2f9-49b6f59fe64e" />
</div>

**Parent class**: arUtil

**Child class**: arType

***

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

