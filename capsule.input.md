Contains functions to interface with input devices.

### Functions
* [isButtonPressed](#isbuttonpressed)
* [getMousePosition](#getmouseposition)

***

#### .isButtonPressed
Returns a value indicating whether the a given button is pressed.

```
capsule.input.isButtonPressed(buttonCode)
```

###### Parameters
* `buttonCode` (**Number**) The code of the button to query.
  Codes are enumerated in [[capsule.buttonCode]].

###### Returns
* (**Boolean**) A value indicating whether the button is pressed.

######## Example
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

#### .getMousePosition
Gets a [[Vector|capsule.Vector]] representing the position of the mouse pointer.
The position of the mouse is calculated relative to the upper left corner of the
browser window.

```
capsule.input.getMousePosition()
```

###### Returns
* (**[[capsule.Vector]]**) A vector representing the position of the mouse.
