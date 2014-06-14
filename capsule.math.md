capsule.math is a collection of useful math functions and properties for game development.

### Properties
* [ANGLE_DOWN](#angle_down)
* [ANGLE_LEFT](#angle_left)
* [ANGLE_RIGHT](#angle_right)
* [ANGLE_UP](#angle_up)
* [HALF_PI](#half_pi)
* [TAU](#tau)

### Functions
* [constrain](#constrain)
* [getLinearInterpolation](#getlinearinterpolation)
* [getModulus](#getmodulus)
* [getRandomAngle](#getrandomangle)
* [getRandomInteger](#getrandominteger)
* [getRandomNumber](#getrandomnumber)
* [isBetween](#isbetween)
* [map](#map)
* [normalize](#normalize)
* [toDegrees](#todegrees)
* [ToRadians](#toradians)

***

#### .ANGLE_DOWN
Represents the angle of a vector, in radians, that points down.

##### Type: `Number`

***

#### .ANGLE_LEFT
Represents the angle of a vector, in radians, that points left.

##### Type: `Number`

***

#### .ANGLE_RIGHT
Represents the angle of a vector, in radians, that points right.

##### Type: `Number`

***

#### .ANGLE_UP
Represents the angle of a vector, in radians, that points up.

##### Type: `Number`

***

#### .HALF_PI
Represents the value of `PI` divided 2.

##### Type: `Number`

***

#### .TAU
Represents the value of `PI` multiplied by 2.

##### Type: `Number`

***

#### .constrain
Constrains the given `value` to the range [`min`, `max`].

```
capsule.math.constrain(value, min, max)
```

###### Parameters
* `value` (**Number**) The number to constrain.
* `min` (**Number**) The lower bound of the range.
* `max` (**Number**) The upper bound of the range.

###### Returns
* (**Number**) A value constrained in the given range.

***

#### .getLinearInterpolation
Computes the linear interpolation of a normal value over the range [`min`, `max`].

```
capsule.math.getLinearInterpolation(value, min, max)
```

###### Parameters
* `value` (**Number**) The value to interpolate.
* `min` (**Number**) The lower bound of the range.
* `max` (**Number**) The upper bound of the range.

###### Returns
* (**Number**) The linear interpolation over the given range.

***

#### .getModulus
Divides the `dividend` by the `divisor` and returns the modulus.
Unlike the remainder operator (`%`), this function returns the
modulus, which is always a positive number.

```
capsule.math.getModulus(dividend, divisor)
```

###### Parameters
* `dividend` (**Number**) The dividend or numerator.
* `divisor` (**Number**) The divisor or denominator.

###### Returns
* (**Number**) The module obtained by dividing the dividend by the divisor.

***

#### .getRandomAngle
Gets a random angle, in radians.

```
capsule.math.getRandomAngle()
```

###### Returns
* (**Number**) A random number in the range [0, `TAU`).

***

#### .getRandomInteger
Gets a random integer in the range [`min`, `max`].

```
capsule.math.getRandomInteger([min=0, max=1])
```

###### Parameters
* `min` (**Number**) The lower bound of the range. Defaults to 0.
* `max` (**Number**) The upper bound of the range. Defaults to 1.

###### Returns
* (**Number**) A random integer in the given range.

***

#### .getRandomNumber
Gets a random number in the range [`min`, `max`).

```
capsule.math.getRandomNumber([min=0, max=1])
```

###### Parameters
* `min` (**Number**) The lower bound of the range. Defaults to 0.
* `max` (**Number**) The upper bound of the range. Defaults to 1.

###### Returns
* (**Number**) A random number in the given range.

***

#### .isBetween
Determines whether the given `value` is in the range [`min`, `max].

```
capsule.math.isBetween(value, min, max)
```

###### Parameters
* `value` (**Number**) The value to be tested.
* `min` (**Number**) The lower bound of the range.
* `max` (**Number**) The upper bound of the range.

###### Returns
* (**Boolean**) A value indicating whether the value is in the given range.

***

#### .map
Maps the given `value` from the source range to the destination range.
The source range is [`fromMin`, `fromMax`].
The destination range is [`toMin`, `toMax`].

```
capsule.math.map(value, fromMin, fromMax, toMin, toMax)
```

###### Parameters
* `value` (**Number**) The value to be mapped.
* `fromMin` (**Number**) The lower bound of the source range.
* `fromMax` (**Number**) The upper bound of the source range.
* `toMin` (**Number**) The lower bound of the destination range.
* `toMax` (**Number**) The upper bound of the destination range.

###### Returns
* (**Number**) The value mapped to the given range.

***

#### .normalize
Normalizes the given `value` in the range [`min`, `max`] over the range [0, 1].

```
capsule.math.normalize(value, min, max)
```

###### Parameters
* `value` (**Number**) The value to be normalized.
* `min` (**Number**) The lower bound of the range.
* `max` (**Number**) The upper bound of the range.

###### Returns
* (**Number**) The normalized value.

***

#### .toDegrees
Converts the given number, representing an angle in radians, into a number
representing the angle is degrees.

```
capsule.math.toDegrees(radians)
```

###### Returns
* (**Number**) The angle represented in degrees.

***

#### .toRadians
Converts the given number, representing an angle in degrees, into a number
representing the angle in radians.

```
capsule.math.toRadians(degrees)
```

###### Returns
* (**Number**) The angle represented in radians.
