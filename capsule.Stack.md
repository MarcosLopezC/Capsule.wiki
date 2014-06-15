Represents a last-in-first-out (LIFO) collection of items.

### Constructor
Initializes a new instance of Stack.

```
new capsule.Stack()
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
Gets the number of items in the Stack.

##### Type: `Number`

***

#### .clear
Removes all the items from the Stack.

```
.clear()
```

###### Returns
* (**capsule.Stack**) Itself.

***

#### .clone
Returns a deep copy of this instance.

```
.clone()
```

###### Returns
* (**capsule.Stack**) A copy of this instance.

***

#### .forEach
Iterates through all the items in the Stack, passing them to the `callback` function.

```
.forEach(callback)
```

###### Parameters
* `callback` (**function(*)**) The function to be called for each item.

###### Returns
* (**capsule.Stack**) Itself.

***

#### .peek
Returns the item at the top of the Stack without removing it.

```
.peek()
```

###### Returns
* (**\***) The item at the top of the Stack or `undefined` if the Stack is empty.

***

#### .pop
Removes and returns the item at the top of the Stack.

```
.pop()
```

###### Returns
* (**\***) The item removed from the Stack.

***

#### .push
Inserts the given item at the top of the Stack.

```
.push(item)
```

###### Parameters
* `item` (**\***) The item to be inserted on top of the Stack.

###### Returns
* (**capsule.Stack**) Itself.
