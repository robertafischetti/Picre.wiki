Picre appears as a Shelf Tab with two buttons: **Playblast Manager** and **Playblast Reviewer**.

The Playblast Manager and Playblast Reviewer are Maya tools designed to simplify the playblast workflow.
Playblast Manager — creates and exports playblasts from Maya using the project's naming and folder conventions.
Playblast Reviewer — allows artists to select playblast versions from multiple shots and sequences and combine them into a single review movie.

Both tools work with the current Maya project, so there is no need to manually enter the project path.

[![Watch the video](https://youtube.com)](https://youtu.be/PWJcYteMVVs)

<iframe width="560" height="315" src="https://youtu.be/PWJcYteMVVs" title="YouTube video player" frameborder="0" allowfullscreen></iframe>

***
The **_Playblast Manager_** captures the project folder and the scene settings; it also allows you to specify the artist name, the sequence and shot sub-folders, and the burn-in overlays you want to add.

Specifically, every time you click on the _Generate Playblast_ button, the tool:
* Reads the active camera, frame range, and resolution from your current scene;
* Works out where the file should go and what version number it should be, based on what's already sitting in that folder;
* Bakes in whichever burn-in fields you've ticked (shot name, frame number, artist, date, camera).
* Saves the shot to a .mov file into the path specified in the _yaml_ file (the default folder pattern is the following: `{project}/movies/{sequence}/{shot}/`)
***

***
The __Playblast Reviewer__ allows artists to select playblast versions from multiple shots and sequences and combine them into a single review movie.
***

**2. How to install it and show it on the Maya shelf**
Get the whole playblast_manager folder and copy it into Maya's scripts directory:

* Windows: C:\Users\<you>\Documents\maya\scripts\
* Mac: ~/Library/Preferences/Autodesk/maya/[your_maya_version]/scripts/
* Linux: ~/maya/scripts/

Open Maya's Script Editor (bottom-right icon, or Windows > General Editors > Script Editor), switch to the Python tab, click into a
viewport first (so there's an active camera to read), then run:

`from playblast_manager.install import install`

`install()`
