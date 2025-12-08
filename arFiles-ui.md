<div align="center">
<img width="624" height="432" alt="arFiles" src="https://github.com/user-attachments/assets/ea4a2e7e-813f-42cc-9f9c-05c0194fcd25" />
</div>


**Parent class**: arType

**Child class**: arAsset

***

arFiles is the core part of the app.

It contains all the components that, similarly to arFiles, are hidden or showed depending on the clicked button, btnAssets or btnFiles.

On the top left there are the button to create a new file scene (the plus icon), open the files folder, open the last version scene (the software icon changes, if I selected the texturing item of the list, the icon shows the Substance Painter icon, and for all the other items it shows the Maya icon).

The Qstacked widget in the centre with the "Modeling files" text is linked to the Qlist on the left, where when a list item is selected the stacked widget shows the page of the same type (Baking with the bake page and so on).

The tick red line on the bottom is the squished layout that gets filled with the arAssets widgets when btnAssets is checked.