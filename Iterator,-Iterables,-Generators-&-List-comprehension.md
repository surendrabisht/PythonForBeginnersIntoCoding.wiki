### Iterable: 

The built-in function range() is the right function to iterate over a sequence of numbers.
It generates an iterator of arithmetic progressions

### Iterator:

Iterator is an object, which allows a programmer to traverse through all the elements of
a collection, regardless of its specific implementation. In Python, an iterator object
implements two methods, iter() and next().

### Generator: iterators where values are generated on the fly when needed. 

def gen(n):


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