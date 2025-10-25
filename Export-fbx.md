Two modes of export: export all or export selection

If nothing is selected the script automatically exports all the assets that respect the following convention

export if:
* if "architectural" (or "props" or "lights") in maya project or in scene name (to decide)
* the selection is a group
* the group is visible
* group or sub-meshes start with SM_


if conditions above are satisfied:

## Export unique asset

if SM_ only in group name:
* prepare the export to "architectural" directory (export_PATH = r"...\Architectural")
* export as one fbx

fbx name: the group name ("SM_...")


## Export blueprint components

if no SM_ in group and SM_ in at least two SM_ sub-meshes:
* the name of the blueprint will be the name of the group cleaned by prefixes/suffixes + "BP_"
* each sub-mesh that starts with SM_ will be exported as single fbx

blueprint name: the group name ("BP_...")
components names: their maya names ("SM_...")



<img width="897" height="750" alt="export_rules" src="https://github.com/user-attachments/assets/65e80b57-d4ed-4991-a81f-cfea0357b670" />

Error if "SM_" is in both the group and the sub-meshes

