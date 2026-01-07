<div align="center">
<img width="562" height="118" alt="arAsset_ui" src="https://github.com/user-attachments/assets/e9226e0a-4251-4e15-b606-da6dbd255a20" />
</div>

**Parent class**: arFiles

***

arAsset is the widget used to populate the layouts in arFiles with the files and assets or blueprints.

When the functions display_assets(), display_blueprints() and display_files() find assets, blueprints and files in their respective folders, a loop starts where for each item of the loop a new instance of the ui is created, assigning the respective name of the item to the label of the instance, the matching screenshot to the button icon and so on.

It is a stacked widget. One page is for representing the static meshes, the second page for representing the blueprints (in development)