Represents a circle that can be drawn or use for collision detection.

### Constructor
Initializes a new instance of a Circle.

```
new capsule.Circle([position, radius, style])
```

###### Parameters
* `position` (**[[capsule.Vector]]**) The initial position of the circle. Optional.
* `radius` (**Number**) The initial radius of the circle. Defaults to `1`.
* `style` (**[[capsule.Style]]**) The initial style of the circle. Optional.

***

### Properties
* [position](#position)
* [radius](#radius)
* [style](#style)

***

### Functions
* [clone](#clone)
* [collidesWith](#collideswith)
* [draw](#draw)
* [isInsideOf](#isinsideof)

***

#### .position
Gets or sets the position of the circle.

##### Type: [[capsule.Vector]]

***

#### .radius
Gets or sets the radius of the circle.

##### Type: `Number`

***

#### .style
Gets or sets the style of the circle.

##### Type: [[capsule.Style]]

***

#### .clone
Returns a deep copy of this instance.

```
.clone()
```

###### Returns
* (**capsule.Circle**) A copy of this instance.

***

#### .collidesWith
Returns a value indicating whether this instance collides with a given circle.

```
.collidesWith(circle)
```

###### Parameters
* `circle` (**capsule.Circle**) The circle to which to test against collision.

###### Returns
* (**Boolean**) A value indicating whether the circles collide.

***

#### .draw
Draws the circle to the given context.

```
.draw(context)
```

###### Parameters
* `context` (**CanvasRenderingContext2D**) The context to which the circle will be drawn.

###### Returns
* (**capsule.Circle**) Itself.

***

#### .isInsideOf
Returns a value indicating whether this instance is inside of the given circle.

```
.isInsideOf(circle)
```

###### Parameters
* `circle` (**capsule.Circle**) The circle to which to test against collision.

###### Returns
* (**Boolean**) A value indicating whether the circles collide.
