# Navigation
| **Functions**      |
|--------------------|
| [*paint.CreateFont*](https://github.com/Dim1xs/hl2gmed-paintlib/wiki/Documentation#paintcreatefont-string-fontname-table-fontdata-) |
| [*paint.GetFont*](https://github.com/Dim1xs/hl2gmed-paintlib/wiki/Documentation#paintgetfont-string-fontname-)    |
| [*paint.Box*](https://github.com/Dim1xs/hl2gmed-paintlib/wiki/Documentation#paintbox-table-boxdata-boolean-outline-)        |
| [*paint.RoundedBox*](https://github.com/Dim1xs/hl2gmed-paintlib/wiki/Documentation#paintroundedbox-table-boxdata-boolean-outline-) |
| [*paint.Text*](https://github.com/Dim1xs/hl2gmed-paintlib/wiki/Documentation#painttext-table-textdata-)       |
| [*paint.TextShadow*](https://github.com/Dim1xs/hl2gmed-paintlib/wiki/Documentation#painttextshadow-table-textdata-number-distance-) |
| **Structures**     |
| [*fontData*](https://github.com/Dim1xs/hl2gmed-paintlib/wiki/Documentation#fontdata)         |
| [*boxData*](https://github.com/Dim1xs/hl2gmed-paintlib/wiki/Documentation#boxdata)          |
| [*textData*](https://github.com/Dim1xs/hl2gmed-paintlib/wiki/Documentation#textdata)         |

# Functions
### `paint.CreateFont( string: fontName, table: fontData )`
> **Create a font, and insert it into custom fonts handle.**
```lua
paint.CreateFont( "TestFont", {
	font = "Roboto",
	size = 32,
	weight = 500
} )
```
### `paint.GetFont( string: fontName )`
> **Find a HFont instance from custom fonts handle.**
```lua
local hFont = paint.GetFont( "TestFont" )
```
### `paint.Box( table: boxData, boolean: outline )`
> **Draw a simple rectangle on the screen, with outline or without.**
```lua
hook.add( "HudViewportPaint", "PaintLibTest", function()
    local tab = 
    {
        pos = { 15, 15 },
        width = 300,
        height = 150,
        color = Color(50,87,155,143),
        outline_color = Color(255,0,0,255),
    }

    paint.Box( tab, true ) 
end)
```
### `paint.RoundedBox( table: boxData, boolean: outline )`
> **Draw a simple rectangle on the screen with rounded corners.**
```lua
hook.add( "HudViewportPaint", "PaintLibTest", function()
    local tab = 
    {
        pos = { 15, 15 },
        width = 300,
        height = 150,
        color = Color(50,87,155,143),
        radius = 50
    }

    paint.RoundedBox( tab ) 
end)
```
### `paint.Text( table: textData )`
> **Draw a text on the screen from specified data.**
```lua
hook.add( "HudViewportPaint", "PaintLibTest", function()
    paint.Text( {
        text = "Hello World!",
        pos = { 15, 5 },
        font = "TestFont"
    } )
end)
```
### `paint.TextShadow( table: textData, number: distance )`
> **Draw a text on the screen with a small shadow in distance.**
```lua
hook.add( "HudViewportPaint", "ImmersiveHUD", function()
    local tab = {
        text = "Hello World!",
        pos = { 15, 5 },
        font = "TestFont"
    }

    paint.TextShadow( tab, 1 )
end)
```

# Structures
## fontData
> for [paint.CreateFont](https://github.com/Dim1xs/hl2gmed-paintlib/wiki/Documentation#paintcreatefont-string-fontname-table-fontdata-)

| type    | name      | description                        |
|---------|-----------|------------------------------------|
| string  | font      | font name in system                |
| number  | size      | font height in pixels              |
| number  | weight    | font boldness                      |
| number  | blursize  | strength of blurring               |
| number  | scanlines | scanline interval                  |
| boolean | antialias | adds smoothing                     |
| boolean | underline | adds underline                     |
| boolean | italic    | makes font italic                  |
| boolean | strikeout | adds a strike through              |
| boolean | symbol    | enables custom symbolic fonts      |
| boolean | rotary    | line in the middle of every symbol |
| boolean | shadow    | shadows on symbols                 |
| boolean | additive  | additive rendering                 |
| boolean | outline   | black outline                      |
## boxData
> for [paint.Box](https://github.com/Dim1xs/hl2gmed-paintlib/wiki/Documentation#paintbox-table-boxdata-boolean-outline-) and [paint.RoundedBox](https://github.com/Dim1xs/hl2gmed-paintlib/wiki/Documentation#paintroundedbox-table-boxdata-boolean-outline-)

| type   | name          | description                                                    |
|--------|---------------|----------------------------------------------------------------|
| table  | pos           | 1st value is X 2nd value is Y <br> example: `pos = { 15, 25 }` |
| number | width         | width of the box                                               |
| number | height        | height of the box                                              |
| number | radius        | radius of box corners<br> *only if it's rounded box*           |
| Color  | color         | primary box color                                              |
| Color  | outline_color | color of box outline<br> *only if you enabled it*              |
## textData
> for [paint.Text](https://github.com/Dim1xs/hl2gmed-paintlib/wiki/Documentation#painttext-table-textdata-) and [paint.TextShadow](https://github.com/Dim1xs/hl2gmed-paintlib/wiki/Documentation#painttextshadow-table-textdata-number-distance-)

| type   | name  | description                                                    |
|--------|-------|----------------------------------------------------------------|
| string | text  | text of the text                                               |
| table  | pos   | 1st value is X 2nd value is Y <br> example: `pos = { 15, 25 }` |
| string | font  | font name                                                      |
| Color  | color | primary text color                                             |