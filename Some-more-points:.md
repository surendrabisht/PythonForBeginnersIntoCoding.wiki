<p><em><span style="text-decoration: underline;"><strong>Python Additional Features</strong></span></em></p>
<p>&nbsp;</p>
<p><strong>1.</strong> The else statement is most commonly used along with the if statement,<br /> but it can also follow a for or while loop, which gives it a different meaning.<br /> With the for or while loop, the code within it is called if the loop finishes <br /> normally (when a break statement does not cause an exit from the loop).</p>
<p><em>for i in range(10):</em><br /><em>&nbsp; &nbsp;if i == 999:</em><br /><em>&nbsp; &nbsp; &nbsp;break</em></p>
<p><em>else:</em><br /><em> print("Unbroken 1")</em></p>
<p><br /> <strong>2.</strong> The else statement can also be used with try/except statements.<br /> In this case, the code within it is only executed if no error occurs in the try statement.</p>
<p>&nbsp;</p>
<p><strong>3</strong>. Ternary Operator<br /><em>a = 7</em><br /><em>b = 1 if a &gt;= 5 else 42</em></p>
<p><br /> <strong>4</strong>.This code will run only when the script is run. if this file is imported as module, them<br /> the cde written under this check will not run.<br /> _name_ will be _main_ only when the program is executed as script.<br /><em>if __name__=="__main__":</em><br /><em> print("This is a script code. will not run on this module import.")</em></p>
<p><strong>5.</strong> The module matplotlib allows you to create graphs based on data in Python.<br /> <strong>6.</strong> The module NumPy allows for the use of multidimensional arrays that are much faster <br /> than the native Python solution of nested lists<br /> <strong>7.</strong> For scraping data from websites, the library BeautifulSoup</p>