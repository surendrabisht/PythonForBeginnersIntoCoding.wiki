### break:
The break statement is used for premature termination of the current loop. We use it with some condition so that when the specified condition arises,
control comes out of the loop and loop terminates.

Ex: If we want to return the no n such that the sum of 1 to n will exactly reach above max sum allowed which is 200. We will break the execution as sum reaches 200 or above 200.
 
**`i=1`<br>**
**`currentSum=0`<br>**
**`maxSum=200`<br>**
**`while i<=1000: `<br>**
 **&nbsp;&nbsp;`if currentSum+i>= maxSum:`<br>**
 **&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`break`<br>**
 **&nbsp;&nbsp;`currentSum=currentSum + i`<br>**
 **&nbsp;&nbsp;`i=i+1`<br>**
**`print(i)`<br>**

### continue:
When continue statement is encountered, current iteration is skipped and further statements in the loop will not execute for current iteration 
and loop goes back to beginning of the current loop for condition checking and starts next iteration.

used to miss any iteration using some condition in between the n iterations.

Ex. Print 1 to 10 no provided to skip printing digit 5.

**`i=0`<br>**
**`while i<10:`<br>**
**&nbsp;&nbsp;`i=i+1`<br>**
**&nbsp;&nbsp;`if i ==5:`<br>**
**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`continue`<br>**
**&nbsp;&nbsp;`print(i)`<br>**

***

### break continue comparison
![break continue](https://github.com/surendrabisht/PythonForBeginnersIntoCoding/blob/master/Images/break_continue_in_loops.png)


***

### pass: 
this keyword is used when you don't have to write any logic but syntactically logic is need at that point. so using this pass keyword will allow to get the code compiled at runtime. Remember as python uses interpreter, code compiled at time of executed. 
<br> it can be used a placeholder for code that will be written in future

**`for x in [0, 1, 2]:`**<br>
  **&nbsp;&nbsp;`pass`**<br>