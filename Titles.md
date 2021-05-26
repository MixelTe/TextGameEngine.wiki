# Titles
Class that contain all titles. Used in [TextGameEngine.init()](TextGameEngine#TextGameEngineinit)
## Constructor
``` ts
const titles = new Titles();
titles.title = "Name of your game";
//or
const titles = new Titles(title, tapToCon);
```
Field    | Description
---------|--------------
title    | Title at the top of the page
tapToCon | Text "Tap to continue" when called [TextGameEngine.wait()](TextGameEngine#TextGameEnginewait) with -1
version  | Engine version. Assign an empty string to remove version tag from page.