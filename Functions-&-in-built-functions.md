### Experience of functions till now
We have been using functions up till now even in basic programs but didn't realize it. Now, we will dig into this topic.
we used **print()** ,**input()** function to print message, value to console screen and take user input in console screen. we re using these functions but we have not created it. Compiler uses the library which are by default imported to our code to use these functions. 

## Functions:
Any peace of code written for a specific and single purpose which can be further used can be described using name and the code is enclosed inside this function name. Every-time one wants to reuse the functionality implemented, can use this function by calling it and the piece of code will execute.
In a way, this is used for code reuse and we don't have to write duplicate code every-time we need same functionality. In big systems, we have multiple instances where we need to run same piece of code for different scenarios or different purpose. So we enclose that logic in functions.
<br>
Function can have any combination of these characteristics i.e. can have 1,2,3 all of them or 1,2 or any combination: <br> 
1. Function can take input .Function can need some parameters to do some  processing.
2. function can give output .These functions return values to the caller so that caller can use this calculated value from the function further.
3. function can process something inside and don't give any output. These functions just do action.


***
### Function parameters and arguments

<br>
Inputs to function while we are declaring are the parameters of the function.
<br>
Passing values to function parameters are called arguments. These arguments are passed while calling the function.

![function arguments and parameters](https://github.com/surendrabisht/PythonForBeginnersIntoCoding/blob/master/Images/07_Parameters-vs-Arguments.jpg)



Some in-built functions are :
* dir() -This function will return all the properties and methods, even built-in properties which are default for all object. Basically will get information about the object's functions.
* help - Get documentation of modules, functions, classes, keywords .
* range() -function that allows user to generate a series of numbers within a given range. 
* Print() - print function to print message.
<br>
<p>
In Python 3.x, the print function has an optional end parameter that is what it prints at the end of the given string.
By default it's a newline character, so equivalent to this:
</p>
`**print("Hello, ", end="\n")**`<br>
`**print("World!")**`<br>
# Hello,<br>
# World!<br>
<br>
`**print("Hello, ", end="")**`<br>
`**print("World!")**`<br>
`# Hello, World!`<br>

### Function as parameters to functions:

a variable can also point to function. Every function has an address in memory. Want to check? <br>
`print(function_name)` will give address.
<br>
Now variable points to this address. Can be said as variable is a function pointer. Just like Delegates in c# language.
<br>

One of the instances where function can passed to function can be
<Br> -> In case you want user to give their custom logic for a part of code in functions you created, so that their code runs as part of your function defined, you can have this implemented.

`def func1():`<br>
&nbsp;&nbsp;&nbsp;`print("custom logic added to existing function succesfully") `<br>
<br>
`def func2(logicToRun):`<br>
&nbsp;&nbsp;&nbsp;`statement1`<br>
&nbsp;&nbsp;&nbsp;`logicToRun()`<br>
&nbsp;&nbsp;&nbsp;`statement2`<br>
 <br>
`func2(func1)`


  



