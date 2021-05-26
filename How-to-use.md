# How to use
## Add styles
``` html
<head>
	<link rel="stylesheet" href="TextGameEngine-styles.css">
</head>
```

## Initialize
``` ts
import { TextGameEngine, Titles } from "./TextGameEngine.js";
const tge = new TextGameEngine();
tge.init();
```

## Write your game
### Print some text to the player
``` ts
tge.print("Welcome to the Text Game!");
```
### Ask the player for a text or number
If you don't use **await** you wont get player answer
``` ts
const num = await tge.num();
const num = await tge.text();
```
### Ask the player to choose something
Don't forget about **await**
``` ts
const options = ["Red", "Blue", "Green"];
const index = await tge.choose(options);
const chosen = options[index];
```
### Add pauses so the player has time to read the text
**await** is also required
``` ts
await tge.wait(); // until the player clicks continue
await tge.wait(2); // two second pause
```
### Clear screen
``` ts
tge.clear(); // remove all lines
tge.clear(5); // remove 5 lines
```


