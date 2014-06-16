Represents the width and height of an object.

### Constructor
Initializes a new instance of Size.

```
new capsule.Size([width, height])
```

###### Parameters
* `width` (**Number**) The initial width. Defaults to `0`.
* `height` (**Number**) The initial height. Defaults to `0`.

***

### Properties
* [width](#width)
* [height](#height)
* [isEmpty](#isempty)

***

### Functions
* [clone](#clone)
* [truncate](#truncate)

***

#### .width
Gets or sets the width, or the vertical component, of this instance.
Must be a positive number.

##### Type: `Number`

***

#### .height
Gets or sets the height, or the horizontal component, of this instance.
Must be a positive number.

##### Type: `Number`

***

#### .isEmpty
Gets a value indicating whether the width and the height are equal to `0`.

##### Type: `Boolean`

***

#### .clone
Returns a deep copy of this instance.

```
.clone()
```

###### Returns
* (**capsule.Size**) A copy of this instance.

***

#### .truncate
Truncates the width and height values to the nearest integer.

```
.truncate()
```

###### Returns
* (**capsule.Size**) Itself.

###### Example
```javascript
var size = new capsule.Size(10.5, 20.9);

// Truncates width to 10, and height to 20.
size.truncate();
```