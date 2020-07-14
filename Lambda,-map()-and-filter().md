### Lambda
A lambda function is a small anonymous function. <br>
Syntax: `<lambda arguments> : <expression>`<br>
Ex:<br><br>
`reverse = lambda string : string[::-1]`<br>
`print(reverse("Lambda"))`<br>


### Map()
The map() function executes a specified function for each item in a iterable. The item is sent to the function as a parameter.<br>
<br>
syntax: `map(function,collection)`<br>
<br>
`nos = [9,11,15]`<br>
`doubleOfnos = map(lambda no: no*2, nos)`<br>
`for x in doubleOfnos:`<br>
&nbsp;&nbsp;`print(x)`<br>
<br>

### filter()
The filter() method constructs an iterator from elements of an iterable for which a function returns true. <br>
syntax: `filter(function,collection)`<br> 
<br>
`ages = [5, 12, 17, 18, 24, 32]`<br>
`adults = filter(lambda age: age>18, ages)`<br>
<br>
`for x in adults:`<br>
&nbsp;&nbsp;`print(x)`<br>