Represents a list of objects that can be accessed by index.

### Constructor
Initializes a new instance of List.

```
new capsule.List()
```

***

### Properties
* [count](#count)

***

### Functions
* [add](#add)
* [clear](#clear)
* [clone](#clone)
* [find](#find)
* [findAll](#findall)
* [forEach](#foreach)
* [getFirst](#getfirst)
* [getIndexOf](#getindexof)
* [getIndexAt](#getindexat)
* [getLast](#getlast)
* [insert](#insert)
* [remove](#remove)
* [removeAt](#removeat)
* [reverse](#reverse)

***

#### .count
Gets the number of items in the List.

##### Type: `Number`

***

#### .add
Add an object to the end of the List.

```
.add(item)
```

###### Parameters
* `item` (**\***) The object or value to be added.

###### Returns
* (**capsule.List**) Itself.

***

#### .clear
Removes all the objects from the List.

```
.clear()
```

###### Returns
* (**capsule.List**) Itself.

***

#### .clone
Creates a deep copy of this instance.
This does not clone the objects inside the list.

```
.clone()
```

###### Returns
* (**capsule.List**) A copy of this instance.

***

#### .find
Searches through all the items in the list and returns the first object to satisfy the predicate.
Returns `undefined` if no item that satisfies the predicate is found.

```
.find(predicate)
```

###### Parameters
* `predicate` (**function(*)**) A callback function that determines whether a given items should be returned.

###### Returns
* (**\***) The item that meets the predicate conditions. If none is found, returns `undefined`.

***

#### .findAll
Similar to [find](#find), but returns an array of all the items that satisfy the predicate instead.

```
.findAll(predicate)
```

###### Parameters
* `predicate` (**function(*)**) A callback function that determines whether a given items should be returned.

###### Returns
* (**\***) An array of items that satisfy the predicate.

***

#### .forEach
Iterates through all the items in the List, passing them to the `callback` function.

```
.forEach(callback)
```

###### Parameters
* `callback` (**function(*)**) The function to be called for each item.

###### Returns
* (**capsule.List**) Itself.

***

#### .getFirst
Gets the first items from the List. Returns `undefined` if the List is empty.

```
.getFirst()
```

###### Returns
* (**\***) The first item from the List or `undefined ` if the List is empty.

***

#### .getIndexOf
Gets the index of a given item on the List. If the item is in multiple places in the List,
it returns the index of the first occurrence.

```
.getIndexOf(item)
```

###### Parameters
* `item` (**\***) The item to locate in the List.

###### Returns
* (**Number | undefined**) The index of the item or `undefined` if its not in the List.

***

#### .getItemAt
Gets the item at the given index.

```
.getItemAt(index)
```

###### Parameters
* `index` (**Number**) The index of the item.

###### Returns
* (**\***) The item at the given index or `undefined` if the index is out of range.

***

#### .getLast
Gets the last item in the List.

```
.getLast()
```

###### Returns
* (**\***) The last item in the List or `undefined` if the List is empty.

***

#### .insert
Inserts the given item into the List at the given index.
If the index is out of range, the item will be added at the end of the List.

```
.insert(item, index)
```

###### Parameters
* `item` (**\***) The item to be inserted.
* `index` (**Number**) The zero-based index at which the item should be inserted.

###### Returns
* (**capsule.List**) Itself.

***

#### .remove
Removes the first occurrence of the given item from the List.

```
.remove(item)
```

###### Parameters
* `item` (**\***) The item to be removed from the List.

###### Returns
* (**Boolean**) A value indicating whether the item was successfully removed from the List.

***

#### .removeAt
Removes an item from the List at the given index.

```
.removeAt(index)
```

###### Parameters
* `index` (**Number**) The zero-based index of the item to be removed.

###### Returns
* (**Boolean**) A value indicating whether the item was successfully removed from the List.

***

#### .reverse
Reverses the order of the List.

```
.reverse()
```

###### Returns
* (**capsule.List**) Itself.
