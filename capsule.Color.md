Represents a RGBA color.

### Constructor
Initializes a new instance of Color.

```
new capsule.Color([red, green, blue, alpha])
```

###### Parameters
* `red` (**Number**) The initial red value. Defaults to 0.
* `green` (**Number**) The initial green value. Defaults to 0.
* `blue` (**Number**) The initial blue value. Defaults to 0.
* `alpha` (**Number**) The initial alpha value. Defaults to 255.

***

### Properties
* [red](#red)
* [green](#green)
* [blue](#blue)
* [alpha](#alpha)

***

### Functions
* [clone](#clone)
* [toString](#tostring)

***

#### .red
Gets or sets the red value of the color.

##### Type: `Number`

***

#### .green
Gets or sets the green value of the color.

##### Type: `Number`

***

#### .blue
Gets or sets the blue value of the color.

##### Type: `Number`

***

#### .alpha
Gets or sets the alpha value of the color.

##### Type: `Number`

***

#### .clone
Returns a deep copy of this instance.

```
.clone()
```

###### Returns
* (**capsule.Color**) A copy of this instance.

***

#### .toString
Returns a string representation of the color in CSS RGBA format.

```
.toString()
```

###### Returns
* (**String**) A string representing the color.

###### Example
```javascript
var color = new capsule.Color(0, 127, 0);

// Equals: "rgba(0, 127, 0, 255)"
var cssValue = color.toString();
```
