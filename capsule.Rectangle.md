Represents a rectangle that can be drawn or used for collision detection.

### Constructor
Initializes a new instance of Rectangle.

```
new capsule.Rectangle([position, size, style])
```

###### Parameters
* `position` (**[[capsule.Vector]]**) The initial position of the rectangle.
* `size` (**[[capsule.Size]]**) The initial size of the rectangle.
* `style` (**[[capsule.Style]]**) The initial style of the rectangle.

***

### Properties
* [position](#position)
* [size](#size)
* [style](#style)

***

### Functions
* [clone](#clone)
* [collidesWith](#collideswith)
* [draw](#draw)
* [isInsideOf](#isinsideof)

***

#### .position
Gets or sets the position of the rectangle.

##### Type: [[capsule.Vector]]

***

#### .size
Gets or sets the size of the rectangle.

##### Type: [[capsule.Size]]

***

#### .style
Gets or sets the style of the rectangle.

##### Type: [[capsule.Style]]

***

#### .clone
Returns a deep copy of this instance.

```
.clone()
```

###### Returns
* (**capsule.Rectangle**) A copy of this instance.

***

#### .collidesWith
Returns a value indicating whether this instance collides with the given `rectangle`.

```
.collidesWith(rectangle)
```

###### Parameters
* `rectangle` (**capsule.Rectangle**) The rectangle to which to test against collision.

###### Returns
* (**Boolean**) A value indicating whether the rectangles collide.

***

#### .draw
Draws the rectangle to the given context.

```
.draw(context)
```

###### Parameters
* `context` (**CanvasRenderingContext2D**) The context to which the rectangle will be drawn.

###### Returns
* (**capsule.Rectangle**) Itself.

***

#### .isInsideOf
Returns a value indicating whether this instance is inside of the given rectangle.

```
.isInsideOf(rectangle)
```

###### Parameters
* `rectangle` (**capsule.Rectangle**) The rectangle to which to test against collision.

###### Returns
* (**Boolean**) A value indicating whether this instance is inside the given rectangle.
