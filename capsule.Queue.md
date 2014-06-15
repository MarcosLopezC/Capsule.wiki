Represents a first-in-first-out collection of items.

### Constructor
Initializes a new instance of Queue.

```
new capsule.Queue()
```

***

### Properties
* [count](#count)

***

### Functions
* [clear](#clear)
* [clone](#clone)
* [forEach](#foreach)
* [peek](#peek)
* [pop](#pop)
* [push](#push)

***

#### .count
Gets the number of items in the Queue.

##### Type: `Number`

***

#### .clear
Removes all the items from the Queue.

```
.clear()
```

###### Returns
* (**capsule.Queue**) Itself.

***

#### .clone
Returns a deep copy of this instance.

```
.clone()
```

###### Returns
* (**capsule.Queue**) A copy of this instance.

***

#### .forEach
Iterates through all the items in the Queue, passing them to the `callback` function.

```
.forEach(callback)
```

###### Parameters
* `callback` (**function(*)**) The function to be called for each item.

###### Returns
* (**capsule.Queue**) Itself.

***

#### .peek
Returns the item at the start of the Queue without removing it.

```
.peek()
```

###### Returns
* (**\***) The item at the start of the Queue or `undefined` if the Queue is empty.

***

#### .pop
Removes and returns the item at the start of the Queue.

```
.pop()
```

###### Returns
* (**\***) The item removed from the Queue.

***

#### .push
Inserts the given item at the end of the Queue.

```
.push(item)
```

###### Parameters
* `item` (**\***) The item to be inserted in the Queue.

###### Returns
* (**capsule.Queue**) Itself.
