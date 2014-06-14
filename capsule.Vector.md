Represents a vector with two components.

### Constructor
Initializes a new instance of Vector.

```
capsule.Vector([x=0, y=0])
```

###### Parameters
* `x` (**Number**) The initial x-component value. Defaults to `0`.
* `y` (**Number**) The initial y-component value. Defaults to `0`.

***

### Properties
* [x](#x)
* [y](#y)
* [length](#length)
* [length2](#length2)
* [angle](#angle)

***

### Functions
* _static_ [getDistanceBetween](#getdistancebetween)
* _static_ [getDistanceBetween2](#getdistancebetween2)
* [add](#add)
* [clone](#clone)
* [cross](#cross)
* [dot](#dot)
* [getAngleBetween](#getanglebetween)
* [normalize](#normalize)
* [reverse](#reverse)
* [rotate](#rotate)
* [scale](#scale)
* [setPolar](#setpolar)

***

#### .x
Gets or sets the x-component of the Vector.

##### Type: `Number`

***

#### .y
Gets or sets the y-component of the Vector.

##### Type: `Number`

***

#### .length
Gets or sets the length of the Vector. Changing the length to `0`
will result in the Vector losing it's direction.

##### Type: `Number`

***

#### .length2
Gets the length of the Vector squared. This property is cheaper to
compute than [length](#length). Use this property if you're only
interested in comparing the length.

##### Type: `Number`

###### Example
```javascript
var vector1 = new capsule.Vector(50, 50);
var vector2 = new capsule.Vector(10, 10);

// Equals vector1.
var longest = vector1.length2 > vector2.length2 ? vector1 : vector2;
```

***

#### .angle
Gets or sets the angle of the vector. Changing this property does not
have any effect if the `length` of the vector is `0`.

##### Type: `Number`

***

#### .getDistanceBetween
Returns the distance between the two given Vectors.

```
Vector.getDistanceBetween(vector1, vector2)
```

###### Parameters
* `vector1` (**capsule.Vector**) The first vector.
* `vector2` (**capsule.Vector**) The second vector.

###### Returns
* (**Number**) The distance between the two Vectors.

***

#### .getDistanceBetween2
Returns the squared distance between the two given Vectors.
This function is useful if you're only interested in comparing the distance. 

```
Vector.getDistanceBetween(vector1, vector2)
```

###### Parameters
* `vector1` (**capsule.Vector**) The first vector.
* `vector2` (**capsule.Vector**) The second vector.

###### Returns
* (**Number**) The squared distance between the two Vectors.

###### Example
```javascript
if (Vector.getDistanceBetween2(a, b) > (10 * 10)) {
    // The distance between Vector a and b is greater than 10.
}
else {
    // The distance between Vector a and b is less than 10.
}
```

***

#### .add
Adds the `vector` to this instance.

```
.add(vector)
```

###### Parameters
* `vector` (**capsule.Vector**) The vector to be added.

###### Returns
* (**capsule.Vector**) Itself.

***

#### .clone
Returns a deep copy of this instance.

```
.clone()
```

###### Returns
* (**capsule.Vector**) A copy of this instance.

***

#### .cross
Computes the magnitude of the cross product between this instance and the given vector.

```
.cross(vector)
```

###### Parameters
* `vector` (**capsule.Vector**) The vector to which to compute the cross product.

###### Returns
* (**Number**) The magnitude of the cross product.

***

#### .dot
Computes the dot product between this instance and the given vector.

```
.dot(vector)
```

###### Parameters
* `vector` (**capsule.Vector**) The vector used to compute the dot product.

###### Returns
* (**Number**) The dot product.

***

#### .getAngleBetween
Gets the angle, in radians, between this instance and the given vector.

```
.getAngleBetween(vector)
```

###### Parameters
* `vector` (**capsule.Vector**) The vector to which to compute the angle.

###### Returns
* (**Number**) The angle between the two vectors.

***

#### .normalize
Turns the vector into a unit vector.

```
.normalize()
```

###### Returns
* (**capsule.Vector**) Itself.

***

#### .reverse
Reverses the direction of vector.

```
.reverse()
```

###### Returns
* (**capsule.Vector**) Itself.

***

#### .rotate
Rotates the vector by the given angle (in radians).

```
.rotate(angle)
```

###### Parameters
* `angle` (**Number**) The angle to rotate.

###### Returns
* (**capsule.Vector**) Itself.

***

#### .scale
Scales the components of the vector by the given factor.

```
.scale(factor)
```

###### Parameters
* `factor` (**Number**) The scale factor.

###### Returns
* (**capsule.Vector**) Itself.

***

#### .setPolar
Sets the x and y components of the vector using a polar coordinate.

```
.setPolar(angle, length)
```

###### Parameters
* `angle` (**Number | null**) The angle of the vector. If null, it uses the current angle.
* `length` (**Number | null**) The length of the vector. If null, it uses the current length.

###### Returns
* (**capsule.Vector**) Itself.
