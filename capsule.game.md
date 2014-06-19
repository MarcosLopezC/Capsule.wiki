Provides functions and properties to run a game.

***

### Properties
* [onStart](#onstart)
* [onDraw](#ondraw)
* [onUpdate](#onupdate)
* [onResize](#onresize)
* [isRunning](#isrunning)
* [context](#context)
* [elapsedTime](#elapsedtime)
* [totalTime](#totaltime)
* [isRunningSlow](#isrunningslow)
* [isFullscreen](#isfullscreen)
* [windowSize](#windowsize)

***

### Functions
* [run](#run)
* [stop](#stop)

***

#### .onStart
Gets or sets the _start_ event handler.
Changing this event handler while the game is running will result in an exception.
The handler will be called with `capsule.game` as its argument.

##### Type: `Function(capsule.game)`

***

#### .onDraw
Gets or sets the _draw_ event handler.
Changing this event handler while the game is running will result in an exception.
The handler will be called with a `CanvasRenderingContext2D` as its argument,
which represents context to which the game should be drawn.

##### Type: `Function(CanvasRenderingContext2D)`

***

#### .onUpdate
Gets or sets the _update_ event handler.
Changing this event handler while the game is running will result in an exception.
The handler will be called with two arguments.
The first argument is a `Number` that represents the time elapsed since the last update, in milliseconds.
The seconds argument is a `Number` that represents the time elapsed since the game began, in milliseconds.

##### Type: `Function(Number, Number)`

***

#### .onResize
Gets or sets the _resize_ event handler.
Changing this event handler while the game is running will result in an exception.
The handler will be called with a [[capsule.Size]] as its argument,
which represents the available client area.

##### Type: `Function(capsule.Size)`

***

#### .isRunning
Gets a value indicating whether the game is running.

##### Type: `Boolean`

***

#### .context
Gets the current graphics context of the game.
This property is always undefined if the game is not running.

##### Type: `CanvasRenderingContext2D`

***

#### .elapsedTime
Gets the number of milliseconds that have elapsed since the last update.

##### Type: `Number`

***

#### .totalTime
Gets the number of milliseconds since the game started.

##### Type: `Number`

***

#### .isRunningSlowly
Gets a value indicating whether the game is taking to long to update or draw.
This property is always undefined if the game is not running.

##### Type: `CanvasRenderingContext2D`

***

#### .isFullscreen
Gets a value indicating whether the game is in fullscreen mode.

##### Type: `Boolean`

***

#### .windowSize
Gets the size of the window.

##### Type: [[capsule.Size]]

***

#### .run
Starts the game.

```
capsule.game.run()
```

***

#### .stop
Stops the game.

```
capsule.game.stop()
```