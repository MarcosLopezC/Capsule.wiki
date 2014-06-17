Contains functions to interface with input devices.

### Functions
* [getMousePosition](#getmouseposition)
* [getState](#getstate)
* [isButtonPressed](#isbuttonpressed)
* [isButtonReleased](#isbuttonreleased)

***

#### .getMousePosition
Gets a [[capsule.Vector]] representing the position of the mouse pointer.
The position of the mouse is calculated relative to the upper left corner of the
browser window.

```
capsule.input.getMousePosition()
```

###### Returns
* (**[[capsule.Vector]]**) A vector representing the position of the mouse.

***

#### .getState
Gets an array containing the state of all the buttons enumerated by [[capsule.buttonCode]].
The states are represented by a _Boolean_ value.
**True** indicates that the button is being pressed.
**False** indicates that the button is released.
Changing the array will not cause side effects.

```
capsule.input.getState()
```

###### Returns
* (**Array**) An array of _Boolean_ values containing the state of all the buttons.

***

#### .isButtonPressed
Returns a value indicating whether the given button is pressed.

```
capsule.input.isButtonPressed(buttonCode)
```

###### Parameters
* `buttonCode` (**Number**) The code of the button to query.
  Codes are enumerated in [[capsule.buttonCode]].

###### Returns
* (**Boolean**) A value indicating whether the button is pressed.

###### Example
```javascript
var isButtonPressed = capsule.input.isButtonPressed;
var code = capsule.buttonCode;

if (isButtonPressed(code.ENTER) {
    // Enter key is being pressed.
}
else {
    // Enter key is released.
}
```

***

#### .isButtonReleased
Returns a value indicating whether the given button is released.

```
capsule.input.isButtonReleased(buttonCode)
```

###### Parameters
* `buttonCode` (**Number**) The code of the button to query.
  Codes are enumerated in [[capsule.buttonCode]].

###### Returns
* (**Boolean**) A value indicating whether the button is released.
