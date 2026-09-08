# Welcome to the Picre wiki!

**Picre** is a **Playblasts In-Context REviewer** (in development) designed to help Maya animators communicate with supervisors. It is a small, artist-facing tool that makes reviewing shots in context faster, without needing to publish to Flow first. It has two components: a Playblast Manager and a Playblasts Reviewer.

**Playblast Manager**

![Playblast Manager](https://github.com/robertafischetti/Picre/blob/main/picre/images/picre_manager_screenshot.png)

It captures the scene settings, reading the active camera, frame range and resolution;
It validates names and paths, ensuring every playblast lands in the right folder with the right name at the next version;
It adds burn-in overlays.

**Playblast Reviewer**

![Playblast Reviewer](https://github.com/robertafischetti/Picre/blob/main/picre/images/picre_reviewer_screenshot.png)

This tool scans the folder where the playblasts have been exported (using the playblast manager) and shows the artist what’s in there. 
The artist ticks the shots they want to review in context, and the tool stitches them into a single clip (each shot will be recognisable thanks to the burn-ins added by the playblast manager).
