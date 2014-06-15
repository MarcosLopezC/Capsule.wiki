Represents a two-dimensional image or animation that can be draw and manipulated on the screen.

### Constructor
Initializes a new instance of Sprite.

```
new capsule.Sprite(path[, origin])
```

###### Parameters
* `path` (**String**) A path to an image file.
* `origin` (**[[capsule.Vector]]**) The origin of the image. Defaults to the center.

***

### Properties
* [origin](#origin)
* [position](#position)
* [rotation](#rotation)
* [scale](#scale)
* [height](#height)
* [isReady](#isReady)
* [width](#width)

***

### Functions
* [draw](#draw)

***

#### .origin
Gets or sets the origin of the Sprite.
The origin determines point around which the Sprite rotates.

##### Type: [[capsule.Vector]]

***

#### .position
Gets or sets the position of the Sprite.

##### Type: [[capsule.Vector]]

***

#### .rotation
Gets or sets the number of radians to rotate the Sprite around its origin.

##### Type: `Number`

***

#### .scale
Gets or sets the scale of the image.
A value of `1.0` represents normal size.
A value of `0.5` represents half size.
A value of `2.0` represents double the size.

##### Type: `Number`

***

#### .height
Gets the height of the sprite, in pixels.

##### Type: `Number`

***

#### .isReady
Gets a value indicating whether the image is loaded and ready to be drawn.

##### Type: `Boolean`

***

#### .width
Gets the width of the sprite, in pixels.

##### Type: `Number`

***

#### .draw
Draws the Sprite to the given `CanvasRenderingContext2D`.

```
.draw(context)
```

###### Parameters
* `context` (**CanvasRenderingContext2D**) The context to which the Sprite will be drawn.

###### Returns
* (**capsule.Sprite**) Itself.
