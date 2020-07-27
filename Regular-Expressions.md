import re
<br> 
import this
<br> 
pattern=r"sonu"
<br> 

<br> 
print(re.match(pattern,"Hi this is sonu bisht from dehradun. \nsonu"))
<br> 
print(re.search(pattern,"Hi this is surendra bisht from dehradun. \nsonu"))
<br> 
print(re.findall(pattern,"Hi this is sonu bisht from dehradun. \nsonuBisht"))
<br> 

<br> 
#### sub function replaces the searched text.
 
str = "My name is David. Hi David."
<br> 
pattern = r"David"
<br> 
newstr = re.sub(pattern, "Surendra", str)
<br> 
print(newstr)
<br> 

#### metacharacters : . (any character); ^ (start of string); $ (end of string) 

#### characterClasses : 
#### [abc][def]  will match ad,ae,af,bd,be,bf,cd,ce,cf.
#### [a-z] ; [A-Z] ;[l-z] ; [0-9] ; [A-Za-z]
 
pattern = r"[A-Z][A-Z][0-9]"
<br> 

<br> 
if re.search(pattern, "LS8"):
<br> 
   print("Match 1")
<br> 

<br> 

#### metacharacter ? means "zero or one repetitions"
#### pattern = r"colo(u)?r" will match color or colour

#### 9 {1,3}  will represent repitition of 9 no of times should be in range of 1 to 3 
#### pattern = r"9{1,3}$"

#### () brackets denotes group/ we can apply metacharacter * + ? on these
 
pattern = r"a(bc)(de)(f(g)h)i"
#### in this bc ,de,fgh and g is a group.
#### groups() will print all groups catured. groups(0) will show whole string matching. groups(1) shows first group.

#### gr(a|e)y this represents pattern gray or grey. can also be written as gr[ae]y

 
#### specail sequences - \d represents digit, \s represents space, and \w represents word, can be aplhanumeric.
#### upper case of these is opposite of what they are. i.e. for ex. \D will represent anything other than digit.

