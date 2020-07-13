### Iterable: 

Iterable are the collections or may be an object which has iterator defined. If any object has iterator defined, it is iterable.<br>
<br>
Such objects must have iter function to get iterator for this object. for loop iterates over these objects with help of iterator .<br>
The built-in function range() is the right function to iterate over a sequence of numbers.It generates an iterator of arithmetic progressions<br>

### Iterator:
Iterator is the object on which next function is called by for loop to get the next value it has to pick. <br>
we can manually also do iteration of a list. <br>
ex.<br>
![iterator and iterable](https://github.com/surendrabisht/PythonForBeginnersIntoCoding/blob/master/Images/iterable%20with%20iterator.PNG)

Iterator is an object, which allows a programmer to traverse through all the elements of
a collection, regardless of its specific implementation. In Python, an iterator object
implements two methods, iter() and next().

### Generator: 
iterators where values are generated on the fly when needed. We use it where we don't want to load all the objects in memory at once and we can load every item one at a time while traversing all the objects. this saved memory.
<br> Generators are helpful when you need to generate a large collection only once. if you need the same collection, you can just use iterator.

![Generator](https://github.com/surendrabisht/PythonForBeginnersIntoCoding/blob/master/Images/generator.png)


***

### List Comprehension:
 A list comprehension creates a new list by applying an expression to each element of an iterable. <br>
<br>
 **The most basic form is:**
<br>
`[ <expression> for <element> in <iterable> ]`
<br><br>Ex.
`squares = [x * x for x in (1, 2, 3, 4)]`

**When using if/else together use them before the loop** <br>
`[x if condition else x.upper()  for x in 'apple']`<br>
<br>
**Double Iteration**<br>
`[str(x) for i in range(3) for x in foo(i)]`
<br>

**Conditional List Comprehensions**<br>
`[<expression> for <element> in <iterable> if <condition>]`