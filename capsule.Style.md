Represents the drawing style of an object. It contains information such as fill color,
outline color, and stroke thickness.

### Constructor
Initializes a new instance of Style.

```
new capsule.Style()
```

***

### Properties
* [fillColor](#fillcolor)
* [strokeColor](#strokecolor)
* [strokeThickness](#strokethickness)

***

### Functions
* [clone](#clone)
* [apply](#apply)

***

#### .fillStyle
Gets or sets the fill (background) color.

##### Type: [[capsule.Color]]

*** 

#### .strokeColor
Gets or sets the stroke (outline) color.

##### Type: [[capsule.Color]]

***

#### .strokeThickness
Gets or sets the stroke (outline) thickness.

##### Type: `Number`

***

#### .clone
Returns a deep copy of this instance.

```
.clone()
```

###### Returns
* (**capsule.Style**) A copy of this instance.

***

#### .apply
Applies the style to the given `CanvasRenderingContext2D`.

```
.apply(context)
```

###### Parameters
* `context` (**CanvasRenderingContext2D**) The context to which the style will be applied.
