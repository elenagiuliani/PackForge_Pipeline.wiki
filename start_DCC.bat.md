It contains the commands the DCC.

The final line changes depending by the ui button triggered or the selected item list of the Qlist widget "listDepartments".

When "Texturing" is selected and btnOpenLastVersionScene or the asset widget clicked, the function press_open_scene (arUtil) is called, the bat executes and the DCC scene starts.

Press_open_scene is set to overwrite specific line of the start_DCC bat file, like this for Maya:

                lines[40] = (
                    f'start "" "%MAYA_DIR%\\bin\\maya.exe" -proj "{workspace_path}" -file "{scene_path}"\n'
                )

or this for Substance Painter:

        if 'texturing' in department:
            lines[40] = (f'start "" "{scene_path}" ')
In the example below the Modeling item is selected, so the buttons highlighted when clicked will overwrite the line 40 of the bat file with the command for opening the scene v003.

<div align="center">
<img width="397" height="288" alt="listDepartments2" src="https://github.com/user-attachments/assets/26cc3027-d3d7-477c-a2a4-9ced986d35e1" />
</div>




