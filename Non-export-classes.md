Classes you don't need to know about.
* [Line](#Line)
* [TextStyles](#TextStyles)

# Line
Base class for all lines

Add new line and get result:
``` ts
const line = new Line();
lineHolder.appendChild(line.mainEl);
line.focus();
const result = line.ask(); //except Line and LineText, because they don't resolve Promise.
```
## Line.ask()
Creates and returns Promise

## Line.focus()
Sets focus to input, if any

## Line.rejectPromise()
Reject Promise with text "TextGameEngine: Line removed before resolve"

used by [TextGameEngine.clear()](TextGameEngine#TextGameEngineclear)