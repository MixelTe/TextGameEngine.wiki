# TextGameEngine

* [Interaction with the player](#Interaction-with-the-player)
* [Useful methods](#Useful-methods)
* [Info pop-up](#Info-pop-up)
* [Styles and formatting](#Styles-and-formatting)

## Constructor
``` ts
const tge = new TextGameEngine()
```

## TextGameEngine.init()
Returns main HTMLDivElement.
``` ts
const mainDiv = tge.init(titles: Titles, appendToBody: boolean);
```
Parameter    | Default           | Description
-------------|-------------------|-------------
titles       | new [[Titles]]\() | All titles
appendToBody | true              | append main HTMLDivElement to body

# Interaction with the player
## TextGameEngine.print()
Print text.
``` ts
tge.print(text: string, newParagraph: boolean);
```
Parameter    | Default | Description
-------------|---------|-------------
text         | ""      | text to print
newParagraph | false   | add space before text

![LineText](https://github.com/MixelTe/TextGameEngine/blob/master/docs/LineText.png)

## TextGameEngine.num()
Ask player for a number
``` ts
const num = await tge.num(min: number | null, max: number | null, useChoose: boolean);
```
Parameter | Default | Description
----------|---------|-------------
min       | null    | Min number, null - no limit
max       | null    | Max number, null - no limit
useChoose | true    | Use [TextGameEngine.choose()](#TextGameEnginechoose) if there are less then 16 int options

![LineGetNum](https://github.com/MixelTe/TextGameEngine/blob/master/docs/LineGetNum.png)

## TextGameEngine.text()
Ask player for a text
``` ts
const num = await tge.text(min: number, max: number, allowSpaces: boolean, trimSpaces: boolean);
```
Parameter   | Default | Description
------------|---------|-------------
min         | 0       | Min text length
max         | -1      | Max text length, -1 - no limit
allowSpaces | true    | Allow typing spaces
trimSpaces  | true    | Trim spaces after finishing input

![LineText](https://github.com/MixelTe/TextGameEngine/blob/master/docs/LineGetText.png)

## TextGameEngine.choose()
Ask player to choose one of the options

Returns index of chosen option
``` ts
const index = await tge.choose(options: string[], everyAtNewLine: boolean, removeNotChosen: boolean);
```
Parameter       | Default | Description
----------------|---------|-------------
options         |         | Options to choose
everyAtNewLine  | false   | Show every option on new line
removeNotChosen | false   | Remove not chosen options after choice

![LineChoose](https://github.com/MixelTe/TextGameEngine/blob/master/docs/LineChoose.png)
# Useful methods
## TextGameEngine.wait()
Pause the game for a while.
``` ts
await tge.wait(seconds: number);
```
Parameter       | Default | Description
----------------|---------|-------------
seconds         | -1      | Seconds to wait, -1 - until player tap continue button

## TextGameEngine.clear()
Remove lines.
``` ts
tge.clear(lineCount: number);
```
Parameter | Default | Description
----------|---------|-------------
lineCount | -1      | Line count to remove, -1 to remove all lines


# Info pop-up
You can add any html element to the info pop-up
## TextGameEngine.getInfDiv()
Get element where you can add yours
``` ts
const infDiv = tge.getInfDiv();
```

## TextGameEngine.openInf()
Open info popup, for example on start
``` ts
tge.openInf();
```

![Popup](https://github.com/MixelTe/TextGameEngine/blob/master/docs/popup.png)


# Styles and formatting
### [[Text formatting]]
## TextGameEngine.setStyles()
```ts
tge.setStyles(styles: string[], useStyles: boolean)
```
Parameter | Default | Description
----------|---------|-------------
styles    |         | List of styles
useStyles | true    | Enable text formatting

Disable text formatting:
```ts
tge.setStyles([], false)
```
