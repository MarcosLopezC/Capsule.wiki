Represents a stopwatch that can be used to measured the elapsed time.

### Constructor
Initializes a new instance of Stopwatch.

```
new capsule.Stopwatch()
```

***

### Properties
* [elapsed](#elapsed)
* [isRunning](#isrunning)

***

### Functions
* [reset](#reset)
* [restart](#restart)
* [start](#start)
* [stop](#stop)

***

#### .elapsed
Gets the number of milliseconds that have elapsed since the stopwatch started.

##### Type: `Number`

***

#### .isRunning
Gets a value indicating whether the stopwatch is running.

##### Type: `Boolean`

***

#### .reset
Resets the elapsed time to 0.

```
.reset()
```

###### Returns
* (**capsule.Stopwatch**) Itself.

***

#### .restart
Restarts the stopwatch, setting the elapsed time to 0.

```
.restart()
```

###### Returns
* (**capsule.Stopwatch**) Itself.

***

#### .start
Start counting the elapsed time.

```
.start()
```

###### Returns
* (**capsule.Stopwatch**) Itself.

***

#### .stop
Stops counting the elapsed time. This function does not reset the elapsed time.

```
.stop()
```

###### Returns
* (**capsule.Stopwatch**) Itself.
