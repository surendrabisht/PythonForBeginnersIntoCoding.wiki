### Short Program to open file 
<br />`import os`<br />`f = open(‘myfile.txt’, 'r')`<br />`firstline = f.readline()`<br />`secondline = f.readline()`<br />`print (firstline)`<br />`print (secondline)`<br />`f.close()`
&nbsp;

### File Open Modes
* **'r' mode:** For reading only.<br />
* **'w' mode:** for writing only. If the specified file does not exist, it will be created.If the specified file exists, any existing data on the file will be erased.<br />
* **'a' mode:**<br />For appending. If the specified file does not exist, it will be created. If the specified file exist, any data written to the file is automatically added to the end<br />
* **'r+' mode:**<br />For both reading and writing.
<br><br>

**for deleting file**<br>
os.remove(‘myfile.txt’)<br>
<br>
**# to rename file**<br>
os.rename(‘oldfile.txt’, ‘newfile.txt’)<br>

there are other commands as well like mkdir, chdir(), etc.



