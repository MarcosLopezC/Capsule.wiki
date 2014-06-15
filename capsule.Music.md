Provides methods and properties to playback music.

### Constructor
Initializes a new instance of Music.

```
new capsule.Music(path)
```

###### Parameters
* `path` (**String**) The path to the music file to be loaded.

***

### Properties
* [duration](#duration)
* [isPaused](#ispaused)
* [isReady](#isready)
* [loop](#loop)
* [position](#position)
* [speed](#speed)
* [volume](#volume)

***

### Functions
* [pause](#pause)
* [play](#play)
* [stop](#stop)

***

#### .duration
Gets the duration of the Music object, in seconds.

##### Type: `Number`

***

#### .isPaused
Gets a value indicating whether the Music object is paused.

##### Type: `Boolean`

***

#### .isReady
Gets a value indicating whether the Music object is ready to be played.
A Music object cannot be played until it loads completely.

##### Type: `Boolean`

***

#### .loop
Gets or sets a value indicating whether the Music object should loop
once it reaches the end.

##### Type: `Boolean`

***

#### .position
Gets or sets the playing position of the Music object, in seconds.

##### Type: `Number`

***

#### .speed
Gets or sets the playback speed of the Music object.
A value of `1.0` represents normal speed.
A value of `2.0` represents double speed.
A value of `0.5` represents half speed.

##### Type: `Number`

***

#### .volume
Gets or sets the playback volume of the Music object.
The volume must be a `Number` is the range [0, 1].
The highest volume is `1.0`.
The lowest volume is `0.0`.

##### Type: `Number`

***

#### .pause
Pauses the Music.

```
.pause()
```

###### Returns
* (**capsule.Music**) Itself.

***

#### .play
Plays the Music.

```
.play()
```

###### Returns
* (**capsule.Music**) Itself.

***

#### .stop
Stops playing the Music and sets the [position](#position) to `0` (the start).

```
.stop()
```

###### Returns
* (**capsule.Music**) Itself.
