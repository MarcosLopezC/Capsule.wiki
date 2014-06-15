Represents a sound effect.

### Constructor
Initializes a new instance of Sound.

```
new capsule.Sound(path[, voices])
```

###### Parameters
* `path` (**String**) The path to the sound file to be loaded.
* `voices` (**Number**) The number of simultaneous playing sounds. Defaults to `10`.

***

### Properties
* [isReady](#isready)
* [isPaused](#ispaused)
* [volume](#volume)
* [duration](#duration)
* [speed](#speed)

***

### Functions
* [play](#play)
* [stop](#stop)

***

#### .isReady
Gets a value indicating whether the Sound is ready to be played.
A sound is not ready until it loads completely.

##### Type: `Boolean`

***

#### .isPaused
Gets a value indicating whether the Sound is paused.

##### Type: `Boolean`

***

#### .volume
Gets or sets the playback volume of the Sound.
The volume must be a `Number` is the range [0, 1].
The highest volume is `1.0`.
The lowest volume is `0.0`.

##### Type: `Number`

***

#### .duration
Gets the duration of the Sound, in seconds.

##### Type: `Number`

***

#### .speed
Gets or sets the playback speed of the Sound.
A value of `1.0` represents normal speed.
A value of `2.0` represents double speed.
A value of `0.5` represents half speed.

##### Type: `Number`

***

#### .play
Plays the sound.

```
.play()
```

###### Returns
* (**capsule.Sound**) Itself.

***

#### .stop
Stops playing the sound.

```
.stop()
```

###### Returns
* (**capsule.Sound**) Itself.
