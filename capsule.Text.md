Represents a string of text that can be drawn and manipulated on the screen.

### Constructor
Initializes a new instance of Text.

```
new capsule.Text([value, font, style])
```

***

### Properties
* [font](#font)
* [position](#position)
* [style](#style)
* [value](#value)

***

### Functions
* [draw](#draw)

***

#### .font
Gets or sets the font of the Text.

##### Type: [[capsule.Font]]

***

#### .position
Gets or sets the position of the Text.

##### Type: [[capsule.Vector]]

***

#### .style
Gets or sets the style of the Text.

##### Type: [[capsule.Style]]

***

#### .value
Gets or sets the value of the Text.

##### Type: `String`

###### Example
```javascript
// Creates a Text object with a value of "Hello".
var text = new capsule.Text("Hello");
// Change text to "Hello world".
text.value += " world";
// Now to "foo".
text.value = "foo";
```

***

#### .draw
Draws the Text to the given context.

```
.draw(context)
```

###### Parameters
* `context` (**CanvasRenderingContext2D**) The context to which the Text will be drawn.

###### Returns
* (**capsule.Text**) Itself.