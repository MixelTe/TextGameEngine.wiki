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

# LineText
Created by [TextGameEngine.print()](TextGameEngine#TextGameEngineprint)
``` ts
const line = LineText(text: string, newParagraph: boolean, styles: TextStyles)
```

# LineGetNum
Created by [TextGameEngine.num()](TextGameEngine#TextGameEnginenum)
``` ts
const line = LineGetNum(min: number | null, max: number | null)
```

# LineGetText
Created by [TextGameEngine.text()](TextGameEngine#TextGameEnginetext)
``` ts
const line = LineGetText(min: number, max: number, trimSpaces: boolean, allowSpaces: boolean)
```

# LineChoose
Created by [TextGameEngine.choose()](TextGameEngine#TextGameEnginechoose)
``` ts
const line = LineChoose(options: (string | number)[], newLine: boolean, removeNotChosen: boolean, styles: TextStyles)
```

# TextStyles
Class that contains user styles and formats text

## TextStyles.style()
Formats text and return HTMLDivElement with text
``` ts
const textDiv = textStyles.style(text: string)
```

## TextStyles.setStyles()
Sets new styles, converts strings into [StyledText](Non-export-classes#StyledText)
``` ts
textStyles.setStyles(styles: string[])
```

## TextStyles.removeFormatting()
Removes formatting symbols from string
``` ts
const text = textStyles.removeFormatting(text: string)
```

# StyledText
Class that contain text and its style
Field       | Default
------------|-------
italic      | false
bold        | false
underline   | false
color       | ""
text        | ""
clearPrev   | false
link        | ""

_clearPrev_ - used by parser




