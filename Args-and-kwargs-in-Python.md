### Type of Paramers in functions
**Default parameters:**
<br>
`def power(no, value=2):` <br>
&nbsp;&nbsp;`return no**2;`<br>
<br><br>	
`power(9)`<br>
`power(9,3)`<br>

**args :**  
<br>single star operator .consider values as tuple. <br>
`def func(*argv):` <br>
&nbsp;&nbsp;`for arg in argv:`  <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`print(arg)` <br>
<br>    
`func('There', 'can', 'be', 'any',"no","of", "arguments","passed")`<br>

**kwargs :** 
<br>double start operator . key arguments. consider values as dictionary collection.

`def func(**kwags):`<br>
&nbsp;&nbsp;`for k,v in kwargs.items():`<br>
&nbsp;&nbsp;&nbsp;&nbsp;`print(f"{k} : {v}")`<br>
<br>
`d= {"name":"surendra", "age":26}`<br>
`func(**d)`<br>
or<br>
`func("name":"surendra", "age":26)`<br>

***

### Order of parameter:
While defining functions with all above type of parameters, order of parameters should be as follows:
1. Parameter
2. *args
3. default parameters
4. **kwargs