<div align="center">
<img width="344" height="246" alt="arScene" src="https://github.com/user-attachments/assets/0e5fb8e5-d568-4fd3-aaab-fa9a568c3db3" />
</div>


**Parent class**: arUtil

***


arScene opens when the btnCreateProject of arFiles is clicked. From the combo box it is possible to select the department (type of project) and the button below ("Create") triggers the function press_open_scene() from arUtil.

arScene is meant to be a pop up look alike. Its parent class is arUtil, so that it inherits the stylesheet and the function press_open_scene() which both creates the DCC scene, Maya project folder and workspace.mel, and opens the DCC existing scene.

