# Titles
Class that contain all titles. Used in [TextGameEngine.init()](TextGameEngine#TextGameEngineinit)
## Constructor
``` ts
const titles = new Titles();
titles.title = "Name of your game";
//or
const titles = new Titles(title, tapToCon, version);
```
Field    | Description
---------|--------------
title    | Title at the top of the page and in the info pop-up
tapToCon | Text "Tap to continue" when called [TextGameEngine.wait()](TextGameEngine#TextGameEnginewait)
version  | Game version, displayed in information pop-up