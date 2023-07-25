# blaya wiki
### Getting set up 
1. Install the source files as a .zip file.
2. Extract, and locate the "Blaya" folder in the un-zipped file.

Steps 3-8 explains how to manually install an add-on in Blender. Feel free to skip to step 10 if you are already familiar.
3. Open Blender -> Edit -> Preferences -> Add-ons.
4. At the top-right corner of the window, click the `Install...` button.
5. Refer back to step 2's path and click the `blenderport.py` script. Make sure you have selected this script and not any other!
6. Click the blue `Install Add-on` button.
7. An Add-on named `3D View: Maya Bridge (Blender Port)` should now appear in the window. Select the checkbox, and exit.
8. If the previous steps have worked correctly, you should see a `Maya` tab in the 3D-viewport's sidebar.

9. Open Maya -> Windows -> General Editors -> Script Editor.
10. Once the Script Editor has opened, click File -> Open Script... and locate the Blaya folder from step 2.
11. Select the script `mayaimport.py` and click Open. Make sure you have selected this script and not any other!
12. Once the script has opened, click the Execute button (looks like a blue play button).
13. Within the `Custom` tab in the shelves, there should be a new folder icon.
![image](https://github.com/chrysly/blaya/assets/113642910/b2712d97-bb6c-4d3d-b615-d1f249208e28)
14. Right-click this icon to import models from Blender.