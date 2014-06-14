# capsule.math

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

===

#### ANGLE_DOWN
Represents the angle of a vector, in radians, that points down.

===

#### ANGLE_LEFT
Represents the angle of a vector, in radians, that points left.

===

#### ANGLE_RIGHT
Represents the angle of a vector, in radians, that points right.

===

#### ANGLE_UP
Represents the angle of a vector, in radians, that points up.

===

#### HALF_PI
Represents the value of `PI` divided 2.

===

#### TAU
Represents the value of `PI` multiplied by 2.

===

#### constrain
Constrains the given `value` to the range [`min`, `max`].

`capsule.math.constrain(value, min, max)`

===

#### getLinearInterpolation
Computes the linear interpolation of a normal value over the range [`min`, `max`].

`capsule.math.getLinearInterpolation(value, min, max)`

===

#### getModulus
Divides the `dividend` by the `divisor` and returns the modulus.
Unlike the mod operator (`%`), which returns the remainder, this function
returns the mathematical modulus, which is always a positive number.

`capsule.math.getModulus(dividend, divisor)`

===

#### getRandomAngle
Gets a random angle, in radians.

`capsule.math.getRandomAngle()`

===

#### getRandomInteger
Gets a random integer in the range [`min`, `max`].

`capsule.math.getRandomInteger([min=0, max=1])`

===

#### getRandomNumber
Gets a random number in the range [`min`, `max`).

`capsule.math.getRandomNumber([min=0, max=1])`

===

#### isBetween
Determines whether the given `value` is in the range [`min`, `max].

`capsule.math.isBetween(value, min, max)`

===

#### map
Maps the given `value` from the source range to the destination range.
The source range is [`fromMin`, `fromMax`].
The destination range is [`toMin`, `toMax`].

`capsule.math.map(value, fromMin, fromMax, toMin, toMax)`

===

#### normalize
Normalizes the given `value` in the range [`min`, `max`] over the range [0, 1].

`capsule.math.normalize(value, min, max)`

===

#### toDegrees
Converts the given number, representing an angle in radians, into a number
representing the angle is degrees.

`capsule.math.toDegrees(radians)`

===

#### toRadians
Converts the given number, representing an angle in degrees, into a number
representing the angle in radians.

`capsule.math.toRadians(degrees)`


