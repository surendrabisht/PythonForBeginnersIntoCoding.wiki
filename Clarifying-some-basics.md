### Scope of Variables

**nonlocal:**
The nonlocal keyword adds a scope override to the inner scope.<br>
<br>
you must use nonlocal in a nested function.<br>
<br>
`def counter():`<br>
&nbsp;&nbsp;`num = 0`<br>
&nbsp;&nbsp;&nbsp;`def incrementer():`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`nonlocal num `  # without nonlocal keyword will not be able to access outside variable<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`num += 1`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`return num`<br>
&nbsp;&nbsp;`return incrementer`


**local:**
<br>
variables inside functions are considered local if and only if they appear in the left side of an assignment<br>
statement. function can read outside variable inside function.<br>

**global:**
<br>
To access variables outside the function, we have to declare global variable name inside function where we want to change its value .<br>
<br>

***
### Use of print function()
In Python 3.x, the print function has an optional end parameter that is what it prints at the end of the given string.
By default it's a newline character, so equivalent to this:


`print("Hello, ", end="\n")`<br>
`print("World!")`<br>
 Hello,<br>
 World!<br>
<br>
`print("Hello, ", end="")`<br>
`print("World!")`<br>
 Hello, World!<br>