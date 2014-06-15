Defines font attributes.

### Constructor
Initializes a new instance of Font.

```
new capsule.Font()
```

***

### Properties
* [bold](#bold)
* [family](#family)
* [italic](#italic)
* [size](#size)

***

### Functions
* [apply](#apply)
* [clone](#clone)
* [toString](#tostring)

***

#### .bold
Gets or sets a value indicating whether the font is bold.

##### Type: `Boolean`

***

#### .family
Gets or sets the font family.

##### Type: `String`

###### Example
```javascript
var font = new capsule.Font();

// Sets the font family to 'Arial'.
font.family = "Arial";
```

***

#### .italic
Gets or sets a value indicating whether the font is italic.

##### Type: `Boolean`

***

#### .size
Gets or sets the font size, in pixels.

##### Type: `Number`

***

#### .apply
Applies the Font to the given `CanvasRenderingContext2D`.

```
.apply(context)
```

###### Parameters
* `context` (**CanvasRenderingContext2D**) The context to which the font will be applied.

###### Returns
* (**capsule.Font**) Itself.

***

#### .clone
Returns a deep copy of this instance.

```
.clone()
```

###### Returns
* (**capsule.Font**) A copy of this instance.

***

#### .toString
Returns a string representation of the Font in CSS Font format.

```
.toString()
```

###### Returns
* (**String**) A string representing the Font.
