The Playblast Manager and Playblast Reviewer are Maya tools designed to simplify the playblast workflow.
* Playblast Manager — creates and exports playblasts from Maya using the project's naming and folder conventions.
* Playblast Reviewer — allows artists to select playblast versions from multiple shots and sequences and combine them into a single review movie.
Both tools work with the current Maya project, so there is no need to manually enter the project path.

Here's a demo video to understand how Picre works in Maya: [![Watch the video](https://youtube.com)](https://youtu.be/PWJcYteMVVs)

***
## **1. Playblast Manager**

The Playblast Manager provides a simple interface for creating playblasts from Maya.
Instead of manually configuring the playblast settings and output location each time, the tool handles the process using the project's predefined structure and naming conventions.
To use it, click on its Maya shelf button. The tool will use the currently active Maya project to determine where the playblast should be exported.

Before creating a playblast:
* Open the Maya scene you want to preview.
* Make sure the correct Maya project is set.
* Open the Playblast Manager.
* Choose the required playblast settings.
* Start the playblast.

The resulting movie is exported into the project's movies directory.

The tool follows the project's naming convention so that playblasts can later be found automatically by the Playblast Reviewer.

Playblasts are organised by sequence and shot:
```text
movies/
├── seq010/
│   ├── sh0010/
│   │   ├── sh0010_v001.mov
│   │   └── sh0010_v002.mov
│   │
│   └── sh0020/
│       └── sh0020_v001.mov
│
└── seq020/
    └── sh0010/
        └── sh0010_v001.mov
```
The version number is automatically incremented when creating new playblasts.
***
## **2. Playblast Reviewer**

The Playblast Reviewer allows you to create a context review from existing playblasts.
Instead of opening each playblast individually, you can select multiple shots and versions and generate one movie containing all the selected playblasts in sequence.

To use it, click on its Maya shelf button. The tool automatically reads the current Maya project's movies folder. You do not need to enter the project path manually.
When the tool opens, the available sequences and shots are loaded into the tree automatically.
The main part of the interface is the playblast tree.
It is organised as:

```text
SEQUENCE
│
├── SHOT
│    └── VERSION
│
├── SHOT
│    └── VERSION
│
└── SHOT
     └── VERSION
```
For example:
```text
☐ seq010
    ☐ sh0010        v002
    ☐ sh0020        v001
    ☐ sh0030        v003

☐ seq020
    ☐ sh0010        v002
    ☐ sh0020        v001
```
Each shot has a version dropdown allowing you to choose which playblast should be included in the review.
When the tool loads the shots, the latest available version is selected automatically, but you can change this manually if you want to review an older version.

Once you have selected the shots and versions you want to review:
* Check the required shots.
* Select the required version for each shot.
* Check the Selected count.
* Click Create Context Review.

The tool will combine the selected playblasts into a single movie, named _context review_., with the clips added in the same order as they appear in the tree.
```text
Context reviews are saved in a dedicated folder:
movies/
└── context_reviews/
    ├── context_review_v001.mov
    ├── context_review_v002.mov
    └── context_review_v003.mov
```
The tool automatically determines the next available version.
***

## **Installation**

The PICRE tools are distributed as a Python package and include an installer that automatically creates the required Maya shelf and installs the_**Playblast Manager**_ and _**Playblast Reviewer**_.

### **1. Copy the picre package**

First, copy the entire picre package into Maya's scripts directory.
The package should be placed inside the Maya version-specific scripts folder:
* Windows: C:\Users\<you>\Documents\maya\scripts\
* Mac: ~/Library/Preferences/Autodesk/maya/<your_maya_version>/scripts/
* Linux: ~/maya/scripts/
```text
The resulting structure should look approximately like:
scripts/
└── picre/
    ├── __init__.py
    ├── install.py
    ├── ...
    └── ui/
        └── ...
```
**Important: Copy the entire picre folder. Do not copy only individual files from the package.**

### **2. Run the installer**

Open Maya and open the Script Editor.
Switch to the Python tab and run:
```text
import picre.install

picre.install.install_picre_shelf()
picre.install.install_manager()
picre.install.install_reviewer()
```
The three installer functions perform the following tasks:

* install_picre_shelf() - Creates the PICRE shelf in Maya;
* install_manager() - Installs the Playblast Manager shelf button/tool;
* install_reviewer() - Installs the Playblast Reviewer shelf button/tool.

After running the installer, the PICRE shelf should appear in Maya, and you can launch the tools directly from it.
