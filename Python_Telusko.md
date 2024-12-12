### #0

* Python is one of the best programming languages and is easy to learn
* Python is used in Machine Learning, Data Science, Big Data, Web Development, and Scripting.
* Python is the fastest-growing language.
* This course of python programming includes:
Basics
Syntax
Concepts

### #1

* In this lecture we will learn:
* Why Python is the fastest-growing language?
* Different areas that use Python
* Features of Python programming language
* Companies that used Python language 
* Different versions of Python


#1
* Python is the fastest-growing language in terms of:
* Number of developers using it
* Number of libraries present in Python
* Number of companies using it
* It is used in many areas:
* Machine Learning
* GUI
* Software Development
* Web Development
* Python is also known as a general-purpose programming language.
* Python is a programming language. It is Interpreted, Object-oriented, High- level language.
* -Python supports both procedure-based as well as object-oriented programming.
* Python was introduced in the year 1989.
* Python is the easiest language to learn, it is so simpler than C, C++, and Java.
* Companies like Google, YouTube, Dropbox, etc. use Python as a main or support language.
* The website known as Reddit is totally written in the Python language.
* Python language was introduced by Guido Van Rossum.
* Python language has multiple versions:
* Python 1.0 - January 1994
* Python 2.0 - October 2000
* Python 3.0 - December 2008
* Python 2.0 is still used in the market but we will learn Python 3.0 in this course as it is the latest.

### #2
* Installation
1. Python from Microsoft or Google and give the path
2. we need IDE - Integrated Development Environment to run, test, or debug code. One famous is Py Charm from Jet Brains.

### #3

* In this lecture we will learn:
* How operations are performed in Python language?
* Different types of Arithmetic operations
* What are strings?
* How strings are used in Python?
* Function in a Python
* Concatenation and Repetition of Strings
* New line character and Raw string

#1
* We will the Python IDLE in this tutorial.
* The language that the computer understands is Binary Code i.e, 0 and 1.
* We use a programming language to write code, which is neither a binary language nor English.
* Programming language has its own protocols and grammar which we use.
* We will write code in a programming language say Python and then it will convert into a binary format that the computer will understand.
* We can perform several operations using Python language.

```
#2
Starting with operations like Addition, Subtraction, Multiplication, and Division.
We do addition, subtraction and multiplication with integer values, and then it gives us answers also in integer data type.
But when performing division with integer values then it gives us an answer in float data type.
Float stands for Floating Point Representation.
When we divide two integer values then it might be possible that the answer can in decimal.
 e.g.,  5/2 = 2.5
As the interpreter wants to give you an exact answer for the division also, it will return it in float.
If you want to get only the quotient part or the integer part of the answer and want to neglect the decimal value, it can be done with the help of (//).
// (double slash) is used for division when you want to return only an integer value in the answer.
// is also called Integer Division or Floor Division.
We can multiple operations in a single statement as well.
We need to follow the proper syntax for the programming language.
If we apply an operation but do not give operands, then it will give an error.
 8+9-        = Error
We can also apply BODMASS rules of mathematics to perform operations.
Double asterisks (**) is used to find the power of a number. 
 number ** power =  2**3 = 2*2*2
To get the remainder, we use the modulus operator (%). 
```

```
#3
String is a combination of characters like "Youtube", "Camera", "Telusko", "Python", etc., all are strings.
Whenever we use strings, we need to use double quotes(" ") or single quotes(' ') with it in python.
If you back-slash(\) to tell the python to ignore the special meaning of that double and single quotes.
If you use a back-slash before a single or double quotes then the quote is also treated as a simple character. 
```

```
#4
Function is a set of tasks that can be done. We need to call functions. There are several functions in Python like the print() function.
Round brackets are used with a function to pass a parameter in it.
We can define our own functions as well. 
```

```
#5
Concatenation is used to combine two things like we can convert two strings into one using concatenation.
Concatenation is done using the (+) operator.
e.g., 'navin' + 'navin' 

Repetition is used to print a single value multiple times like we can print a string like "Navin" multiple times.
Repetition is done using the (*) operator.
e.g.,  'navin' * 3 
```

```
#6
(\n) has a special meaning in Python. It is used to enter a new line.
To print the original string or to neglect the meaning of \n, we have to use a Raw String.
Raw string is a string that returns it as it is without making any changes to it. 
We have to specify (r) before the quote to print the same string that is present inside the quotes. 
```

* We right in IDLE - 8 / 2 & enter then it is = 4.0(Float) But if I write 8 // 2 then = 2, only 2 without float.
* When I want cube or like y³, then we can write 2*2*2 or 2 ** 3.
* When I divide 10/3, it'll give and as we want with float or without but what if we want modular when we divide like 3*3 = 9 then 10-9 = 1. i.e 10 % 3.
* To print with ' & ". print('Raj') & print("Raj") are same.
* Now I want - Raj's laptop, means there is single quote in statement so we use double quote with print, print"Raj's Laptop")
* Vice Versa - Raj "LAP", means double quote, so now single with print, print('Raj "LAP"')
* what if we want both - Raj's "LAP", print('navin\'s "LAP"), use slash which character we want to use as text so put slash before that character.
* 'navin'+'navin' = navinnavin, 3 * 'navin' = navinnavinnavin, print(10 * 'fg') = fgfgfgfgfgfgfgfgfgfg
* print('c:\docs\navin') = c:\docs
                            avin  . \n creates new line. What if want proper full sentence. We want raw string, so for that we use raw string which is r.
*print(r'c:\docs\navin') = c:\docs\navin

### #4 Variables

* In this lecture we are discussing variable in python:
* Variable: It is a container where we can put our value
```
e.g 
 x=2 [#here](https://www.youtube.com/hashtag/here) x is variable and 2 is value
 x+3
 5
y=3

Note:If I want to use output of previous operation so we use underscore (_) 
 _+y
8  # previous output 5 and y is 3 

Use String as a variable:
-- Strings in python are surrounded by either single quotation marks, or double quotation marks.
-- e.g  "shiva" ,'shiva'

Assign String to a Variable:
-- Assigning a string to a variable is done with the variable name followed by an equal sign and the string:
name='shiva'
name
shiva
```

* **Slicing String**:
* we can return a range of characters by using the slice syntax.
* Specify the start index and the end index, separated by a colon, to return a part of the string.

```
-- Get the characters from position 2 to position 5 (not included):
name='youtube'
name[2:5]
 'utu'

Slice From the Start:
name[:5] [#from](https://www.youtube.com/hashtag/from) starting to index 5 (exclude)
 'youtu'

Slice To the End:
name[2:] [#from](https://www.youtube.com/hashtag/from) 2nd index to end
 'utube'
```
```
Negative Indexing:

0    1   2   3    4   5   6   [#positive](https://www.youtube.com/hashtag/positive) indexing
y    o   u   t    u   b   e
-7  -6  -5  -4   -3  -2  -1   [#Negative](https://www.youtube.com/hashtag/negative) indexing 

name[-1]
'e'

 name[:-1]
 'youtub'
name[:]
 'youtube'
 name [:0]
''
name[-5:-2]
'utu' 
```
```
Concatenate String:
 name+ ' telusko'
 'youtube telusko'
```

* In IDLE, I write x=2 and enter it was stored and then write x and enter it shows value 2 and same for y as well which is 4. Then when I write x+y and enter it'll come 6 i.e 2+4. Now I write 12+y and enter it is 16. now I want last answer and plus x with it then I'll write _+x & enter so it'll consider _ means last and was 16 and + 2 which is x is 18.

![image](https://github.com/user-attachments/assets/7e421aae-3b62-4f8c-ab36-dcf4a581258c)

* Variables with Strings.

![image](https://github.com/user-attachments/assets/98588297-c564-4196-a1bb-a8cf5d753198)
![image](https://github.com/user-attachments/assets/e38d1e5d-529d-447a-a82e-38ff4b11dc96)

* Length = len(variablename)

### #5 List in Python

* In this lecture we will learn:
* What is a list in Python?
* Lists are mutable
* Creation of a list in Python
* Methods available with the list
* Functions performed with a list
```
#1
List is a collection of elements.
Lists are used to store multiple items in a single variable.
We have to use a square bracket [], and in that square bracket, we can store multiple values.
We can print the list through the variable name.
Lists are Mutable which means values can be changed in the list.
We can also get the single value from the list using the index value.
The index value is 1 less than the size of a list as the index value starts from 0.
e.g., If the size of the list is 5, then its index value lies in the range of 0 to 4.
We can fetch only those values from a list that are in the range of index values of it.
We can also get a sub-list of a list by using the slicing in a list.
We can also fetch the value from a list through negative numbers similar to strings.
A list of strings can also be created.
We can also create a list that can store values of different data types.
Like it can store integer value, float value, string value etc, in a single list.
A list of lists can also be created which means a list can also store different lists in it as well.
```
```
#2
Several operations can also be performed using it and it has many in-built functions and methods to use.
nums. shows all the functions that are available with the list.
Ctrl + Space can also be used to show the methods.
append method is used to add a new value to the end of a list.
clear will clear the entire list.
insert method can add a value in between the list at the specified index.
A particular element can also be deleted through the remove method.
pop method will also remove the element through the index value and return that deleted element as well.
If you don't specify the index value in the pop method, it will delete and return the last element from the list.
del is a command through which you can delete a sub-list or multiple values from a list.
 del list name[start:end]
extend method is used to add multiple values or a sub-list in a list.
sort method is used to get listed in the sorted order.
 nums.sort()
```
```
#3
min() function is used to get the minimum value present in a list.
max() function is used to get the maximum value of a list.
sum() function returns the sum of all of the values present inside the list.
```
* Numbers in List

![image](https://github.com/user-attachments/assets/94de45c6-6b27-4724-bc71-0c7978c8cea3)

* Strings in List
```
names = ['Chirag','Dhrupal','Shah']
names
['Chirag', 'Dhrupal', 'Shah']
values = [9.5,'Chirag',25]
mil=[nums,names]
mil
[[25, 12, 36, 95, 14], ['Chirag', 'Dhrupal', 'Shah']]
nums.append[45]
Traceback (most recent call last):
  File "<pyshell#57>", line 1, in <module>
    nums.append[45]
TypeError: 'builtin_function_or_method' object is not subscriptable
nums.insert(2,77)
nums.remove(14)
nums
[25, 12, 77, 36, 95]
nums.insert(3,10)
nums
[25, 12, 77, 10, 36, 95]
//it means (3,10), where 3 means third position & 10 is where it will be on that position
SyntaxError: invalid syntax
nums.pop(1)
12
nums
[25, 77, 10, 36, 95]
//pop will remove that index number digit
SyntaxError: invalid syntax
nums.pop()
95
nums
[25, 77, 10, 36]
means when i dont write anything in pop then it will remove the last one.
SyntaxError: invalid syntax
del nums [2:]
nums
[25, 77]
when we want to dele multiple then use this
SyntaxError: invalid syntax
nums.extend([12,15,14,18])
nums
[25, 77, 12, 15, 14, 18]
//To add multiple
SyntaxError: invalid syntax
min(nums)
12
max(nums)
77
nums.sort()
nums
[12, 14, 15, 18, 25, 77]
```

### #6 Tuple & Set

* In this lecture we will learn:
* What are Tuples in Python
* Tuples re immutable
* Methods used with tuples
* When to use tuples over lists?
* What are Sets in Python?
* Properties of Sets
```
#1
Tuples:-
Tuple is almost similar to a list in which we can store multiple values.
Tuples are Immutable and we can change values in them.
To define a tuple, () round brackets are used.
We can fetch the values from a tuple using the index value that can be given in a square bracket.
Tuple will give an error when you tried to change a value in it.
```
```
#2
count method is used to count the occurrences of an element in a tuple. It counts the number of times that an element is present in a tuple.
e.g., If an element of value 5 is present two times in a tuple, then the count method returns 2.
```
```
#3
We can use tuples when we want a list of multiple values but we do not want to change it.
Iteration in the tuple is faster than the list.
```
```
#4
Sets:-
Set is a collection of unique elements.
To define the set, we use the {} curly brackets.
Set never follows the sequence or doesn't maintain the sequence.
When we print the set, then the sequence of values in output will be different from the sequence of input.
Duplicate values present in a set will be printed only once in an output.
Set uses the concept of Hash. Hash is used to improve the performance as it fetches the values as fast as possible.
Indexing is not supported in sets as it does not follow sequencing.
Values can not be changed in a set also because index value is not supported.
```
```
Set is the collection of non repeated elements while list is the collection of any type of element and any number of times.
Set is define by { }
List is define by [ ]
Differences
Set: no order,immutable,flower braces,no duplicates allowed
List:order,muttable,closed braces
```
```
1. Set is collection of objects which is shows in curly brackets{} wher list shows in square brackets[]
2. Set is collection of objects where repeation of objects is not allowed but in list repeation of objects is allowed.
3. In set indexing and slicing operation not applied bcz in set sequence is not defined but list performs indexing and slicing.
```
```
tup=(21,36,25,41)
tup
(21, 36, 25, 41)
tup(1)
Traceback (most recent call last):
  File "<pyshell#82>", line 1, in <module>
    tup(1)
TypeError: 'tuple' object is not callable
tup[1]
36
//list can be used with square brackets & tuple with rounded
SyntaxError: invalid syntax
tup[1]=1
Traceback (most recent call last):
  File "<pyshell#85>", line 1, in <module>
    tup[1]=1
TypeError: 'tuple' object does not support item assignment
s=(1,21,3,4,25)
s
(1, 21, 3, 4, 25)
s=(1,2,3,4,5,4,6,5,6)
s
(1, 2, 3, 4, 5, 4, 6, 5, 6)
s = (1,2,3,4,5,4,5)
s
(1, 2, 3, 4, 5, 4, 5)
s={1,2,3,4,5}
s
{1, 2, 3, 4, 5}
s={1,5,8,4,1,2,5}
s
{1, 2, 4, 5, 8}
//curly bracket means set
SyntaxError: invalid syntax
//in set indexing is not possible as it changes indexing
SyntaxError: invalid syntax
set[1]
set[1]
s[1]
Traceback (most recent call last):
  File "<pyshell#99>", line 1, in <module>
    s[1]
TypeError: 'set' object is not subscriptable


```

### Dictionary in Python
```
In this lecture we are discussing about Dictionary:
-- if you want to accessing the data by using key then we are using dictionary
-- Dictionary uses key and value pair
key and value  
in python 
data={1:'Navin',2:'kiran',4:'Harsh'} # 1 is key and Navin is value and 2 is key and kiran is value and 4 is key and Harsh is value
```
```
property of dictionary:
-- key must be immutable and unique
   immutable means we can't change the value
   unique means we can't repeat the key 
-- value can be anything
-- we can access the value by using key 
-- we can't access the value by using index
-- we can't access the value by using value
```
```
fetching the value from dictionary
data[4] # we can access the value by using key here key is 4
data[3] # you get error because key is not present in dictionary
```
```
get() method:
-- we can access the value by using get() method
-- if key is present in dictionary then it will return the value
-- if key is not present in dictionary then it will return None
data.get(1) 
data.get(3) # not get  anything 
print(data.get(3)) # it will return None
data.get(1,'Not Found')
data.get(3,'Not Found')
```
```
use of zip() method:
-- we can combine the two list by using zip() method
-- it will return the tuple
keys = ['Navin','Kiran','Harsh']
values=['Python','Java','JS']
```
```
use of dict() method:
-- we can convert the tuple into dictionary by using dict() method
data=dict(zip(keys,values))
data['Kiran']
data['Monika'] # it will give error because key is not present in dictionary
```
```
add the value in dictionary:
data['Monika']='CS'
data
```
```
delete the value from dictionary:
del data['Harsh']
```
```
Nested Dictionary:
-- we can store the dictionary inside the dictionary
prog={'JS':'Atom','CS':'VS','Python':['Pycharm','Sublime'],'Java':{'JSE':'Netbeans','JEE':'Eclipse'}}
prog
prog['JS']
prog['python'][1]
prog['Java']
prog['Java']['JEE']
```

```

data={1:'Chirag',2:'Shah',4:'Dhrupal'}
data
{1: 'Chirag', 2: 'Shah', 4: 'Dhrupal'}
data[4]
'Dhrupal'
data[3]
Traceback (most recent call last):
  File "<pyshell#103>", line 1, in <module>
    data[3]
KeyError: 3
data.get(2)
'Shah'
data.get(3)
// No error with get method
SyntaxError: invalid syntax
print(data.get(3))
None
data.get(1,'NA')
'Chirag'
data.get(3,'NA')
'NA'
// merge 2 dictionary
SyntaxError: invalid syntax
keys = ['a','b','c']
values = ['1','2','3']
data=dict(zip(keys,values))
data
{'a': '1', 'b': '2', 'c': '3'}
// add data into existing dictionary
SyntaxError: invalid syntax
data['a']
'1'
data['d']='5'
data
{'a': '1', 'b': '2', 'c': '3', 'd': '5'}
del data['4']
Traceback (most recent call last):
  File "<pyshell#119>", line 1, in <module>
    del data['4']
KeyError: '4'
del data['3']
Traceback (most recent call last):
  File "<pyshell#120>", line 1, in <module>
    del data['3']
KeyError: '3'
del data['a']
data
{'b': '2', 'c': '3', 'd': '5'}

```
```
// crating dictionaries with list in it.
SyntaxError: invalid syntax
prog={'js':'a','cs':'b','python':['c','d'],'java':{'jse':'netbeans','jee':'eclipse'}}
prog
{'js': 'a', 'cs': 'b', 'python': ['c', 'd'], 'java': {'jse': 'netbeans', 'jee': 'eclipse'}}
prog[python]
Traceback (most recent call last):
  File "<pyshell#127>", line 1, in <module>
    prog[python]
NameError: name 'python' is not defined
prog['python']
['c', 'd']
prog['python'][1]
'd'
prog['java']
{'jse': 'netbeans', 'jee': 'eclipse'}
prog['java']['jee']
'eclipse'
```
### #7 Set Path & Help

```
In this lecture we are discussing how to set path in window and use of help() function in python:
 
-- in previous lecture we are using idle
-- Now we are using cmd
if you want to work on cmd 
in cmd python # check python is installed or not
in cmd python --version # check version of python

get path of python :
basically python is installed in c drive
so path of python is c:\python27 or c:\python34 
or 
go to users folder
then go to appdata
then go to local
then go to program
then go to python
then go to python34
then go to python.exe
then copy the path of python.exe
then paste it in environment variable
path of python is c:\users\appdata\local\program\python\python34

temporary path set using cmd:
step 1: open cmd
step 2: set path=c:\users\appdata\local\program\python\python34 
step 3: python # check python is installed or not

permanent path set using cmd:
set path of python in environment variable
step 1: right click on my computer
step 2: click on properties
step 3: click on advance system setting
step 4: click on environment variable
step 5: click on path
step 6: click on edit
step 7: click on new
step 8: paste the path of python
step 9: click on ok

restart your cmd
and type python 
it working 
if not working then restart your pc
and type python

in python we have help function  using that we can get help of any function:
help()
 topics # it will show all the topics
 modules # it will show all the modules
 keywords # it will show all the keywords
```
* Open python 3.2 shell & it will open kind of cmd of python, you can write help(), enter and then write topics enter, then can select any keyword for which yo're looking for help. write quit to leave help.


### #8 Python Editor | Sublime Text(Sublime as Python Editor

* In this lecture we will learn:
* What is Sublime text?
* Why use Sublime editor?
* Steps to run code in Sublime Editor
```
#1
Sublime is a light-weighted python editor where we write our python codes.
We can also use the free version of sublime.
Sublime is a lightweight, cross-platform code editor.
It is fast, easy to use and also supports community support.
```
```
#2
Steps to run the Python code in Sublime:-

Step 1: Download the latest Sublime Editor as per your operating system.
Step 2: Do the setup and install the sublime.
Step 3: After installing it, Open the Editor.
Step 4: Write the code and save it.
Step 5: Go to the Tools option, and then build System and select the language "Python".
Step 6: Run the code by using the Ctrl + V.
Step 7: Desired output will be printed
```

### #9 More on Variables

* In this lecture we will learn:
* Variables in Python
* Memory area of variables in Python
* How to get the address of a variable?
* Garbage collection
* Data types in Python
```
#1
Every variable has its address.
In Python, the id() function is used to get the address of a variable.
We can also assign the value of one variable to any other variable.
In python, whenever you create multiple variables and if they have the same data then they will point towards the same box or same memory area.
Everything is an object in Python.
Variables are also known as tags as we tag the value with a variable.
If the same variable store multiple values, then that variable will point towards the new memory area where the new value is get stored.
```
```
#2
If there is any data present in the memory that is not referenced by any variable, then that will be removed from the memory by the Garbage collector.
```
```
#3
The value of variables can be changed but the value of the constant remains the same.
In python, we represent constants through capital letters.
type() function is used to get the data type of value of a variable.
Besides in-built data types, we can also create our own types.
```

### #10 Data Types in Python

* In this lecture we are discussing about DataTypes in Python:
* -- why it is important?
* -- how to use it ?
```
Python has several built-in data types. Here are some of the most common ones:

![image](https://github.com/user-attachments/assets/863549e4-0606-4795-b25b-687c2d4712bc)

i) NoneType: This is a special data type that represents the absence of a value. It is similar to null in other languages.
ii) Numbers: These can be integers, floating-point numbers, or complex numbers.
iii) Booleans: These are values that represent True or False.
iv) Lists: These are ordered collections of objects, enclosed in square brackets.
v) Tuples: These are similar to lists, but are immutable (i.e., their contents cannot be changed), and are enclosed in parentheses.
vi) Sets: These are unordered collections of unique elements, enclosed in curly braces.
vii) Strings: These are sequences of characters, enclosed in single or double quotes.
viii) Ranges: These are immutable sequences of numbers, and are commonly used to iterate over a sequence of numbers in a for loop.
ix) Dictionaries: These are collections of key-value pairs, enclosed in curly braces.
 ```
```
i)None Type
a=None
type(a)
```
```
ii)Numbers
int: if you want to assign a integer value to a variable 
a=5
type(a)

float: if you want to assign a float value to a variable 
num =2.5 
type(num) 

complex: if you want to assign a complex value to a variable
num =2+9j 
type(num)

type conversion:  if you want to convert one data type to another data type 
a=5.6
b=int(a) 
type(b) # output : int
k=float(b) 
type(k) # output : float
c=complex(4,5)
type(c) # output : complex
```
```
iii)boolean: if you want to assign a variable with a boolean value
a= True
type(a)  # output : bool
bool=3 less then5 
True 
type(bool)
 
Sequence data types : if you want to assign a variable with multiple values 
List, Tuple, Set, String, Range.
```
```
iv) List  if you want to assign a variable with multiple values and you want to change the values 
-- In Python, a list is a collection of ordered and mutable elements enclosed
in square brackets. Lists are one of the most commonly used data structures in 
Python because of their versatility and flexibility.

lst=[25,36,45,12]
type(lst) # output : list
```
```
v) Tuple:  if you want to assign a variable with multiple values and you donot want to change the values make immutable 
-- In Python, a tuple is a collection of ordered and immutable elements enclosed in parentheses. 
Tuples are similar to lists, but they cannot be modified once they are created, which makes them 
useful for storing data that should not be changed during the program's execution.

t=(25,36,45,12,7)
type(t) # output : tuple
```
```
vi) Set:  if you want to assign a variable with multiple values and you donot want to change the values and you donot want to duplicate values 
-- In Python, a set is an unordered collection of unique elements enclosed in curly braces.
Sets are useful for storing data that should not contain duplicates, such as a list of
users on a website.

s={25,36,45,12,25,36}
type(s) # output : set
[#output](https://www.youtube.com/hashtag/output): {36, 12, 45, 25}
```
```
vii) String: if you want to assign sequence of characters to a variable
-- In Python, a string is a sequence of characters enclosed in single or double quotes.
Strings are immutable, which means that they cannot be modified once they are created.

str = "hello"
type(str) # output : str

we are not talk about char data type in python
st='a' # every character is a string in python

viii) Range: if you want to assign a variable with multiple values and you don't want to change the values and you want to generate a sequence of numbers
-- In Python, a range is a sequence of numbers that is immutable and iterable.
Ranges are commonly used to iterate over a sequence of numbers in a for loop.

range(10) # range data type
type(range(10))  # output : range 
list(range(2,10,2)) # output : [2, 4, 6, 8]
```
```
ix) Dictionary:  if you want to assign a variable with multiple values and you donot want to change the values and you want to assign a key to each value 
-- In Python, a dictionary is a collection of key-value pairs enclosed in curly braces.

d={1:'a',2:'b',3:'c'}
type(d)

d1={'navin':'samsung','rahul':'iphone','kiran':'oneplus'} 
d1.values() # output : dict_values(['samsung', 'iphone', 'oneplus'])
d1.keys() # output : dict_keys(['navin', 'rahul', 'kiran'])
d['rahul'] [#output](https://www.youtube.com/hashtag/output) : 'iphone'
d1.get('kiran') [#output](https://www.youtube.com/hashtag/output) : 'oneplus'
```
* **Numeric**

![image](https://github.com/user-attachments/assets/3d9046d2-0f56-4c94-9c9e-937766271d34)

```
>>> num=2.5
>>> type(num)
<class 'float'>
>>> num=5
>>> type(num)
<class 'int'>
>>> num=6+9j
>>> type(num)
<class 'complex'>
>>> a=5.6
>>> b=int(a)
>>> type(b)
<class 'int'>
>>> b
5
>>> k=float(b)
>>> k
5.0
>>> k=6
>>> c=complex(b,k)
>>> c
(5+6j)
>>> c=complex(k)
>>> c
(6+0j)
>>> c=complex(b)
>>> c
(5+0j)
>>> a=7
>>> c=complex(a,b,k)
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: complex() takes at most 2 arguments (3 given)

>>> b=5
>>> k=6
>>> b<k
True
>>> bool = b<k
>>> bool
True
>>> type(bool)
<class 'bool'>
>>> b=5
>>> k=6
>>> b<k
True
>>> bool = b<k
>>> bool
True
>>> type(bool)
<class 'bool'>
```

![image](https://github.com/user-attachments/assets/b9977a93-8378-4f24-8c04-7b1ac28ba4c5)

* **Sequence**

```
it (AMD64)] on win32
Type "help", "copyright", "credits" or "license" for more information.
>>> lst=[1,2,3]
>>> type(lst)
<class 'list'>
>>> s={1,2,3}
>>> type(s)
<class 'set'>
>>> t=(1,2,3)
>>> type(t)
<class 'tuple'>
>>> st="abc"
>>> type(st)
<class 'str'>
>>> range(10)
range(0, 10)
>>> list(range(20))
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19]
>>> list(range(15))
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14]
>>> list(range(3,15,3))
[3, 6, 9, 12]
>>> type(range(1))
<class 'range'>
```

* **Dictionary**
* In the dictionary, all the keys should be unique.
* you have to use curly brackets now why curly brackets because keys should not repeat and what doesn't repeat set and set uses curly brackets so it makes more sense here.
```
 d={'a':'1','b':'2','c':'3'}
>>> d
{'a': '1', 'b': '2', 'c': '3'}
>>> d.keys()
dict_keys(['a', 'b', 'c'])
>>> d.values()
dict_values(['1', '2', '3'])
>>> d['a']
'1'
>>> d.get('b')
'2'
```

### #11 Operators

* In this lecture we will learn:
* Different types of operators in Python
* Use of different operators
* Operation performed between different operators
* Logical operators and their uses
```
#1
Types of operators in Python:
1. Arithmetic operators
2. Assignment operators
3. Relational operators
4. Logical operators
5. Unary operators
Arithmetic operators are used to perform mathematical operations like addition, subtraction, multiplication, division, etc.
Assignment operation is performed with the help of equal to(=), in which we can assign a value to the variable.
We can also do the assignment by short-hand which means performing an arithmetic operation and then assigning the value both at the same time.
We can also assign the values in one line for two variables.
 a,b = 5,6
Unary operator takes a single operand in an expression or a statement.
Comparison can be performed with the help of relational operators.
Comparison operators return a boolean value or True or False.
```
```
#2
If you want to combine two or more conditions and then check the relation between them, then logical operators are used.
Logical operators include And, Or and Not.
Logical operators follow the truth table for And,  Or, and Not operators.
And the operator returns True when both conditions are true otherwise returns False. 
Or the operator returns True when any of the conditions or both the conditions are True otherwise it returns False.
Not the operator reverses the value of the output.
```

* **Arithmetic**
```
#Arithmetic
>>> x=2
>>> y=3
>>> x+y
5
>>> x-y
-1
>>> x*y
6
>>> x/y
0.6666666666666666
```

* **Assignment**
```
#Assignment
>>> x=x+2
>>> x
6
>>> x+=2
>>> x
8
>>> x*=3
>>> x
24
>>> a,b=5,6
>>> a
5
>>> b
6
```

* **Unary**
```
#Unary
>>> n=7
>>> n
7
>>> -n
-7
>>> n=-n
>>> n
-7
```

* **Relational**
```
#Realtional
>>> a<b
True
>>> a>b
False
>>> a==b
False
>>> a=6
>>> a==b
True
>>> a>=b
True
>>> a<=b
True
>>> a!=b
False
```
* **Logical**
```
 #Logical
>>> #And,Or,Not
>>> a=5
>>> b=6
>>> a<8 and b<9
True
>>> a<8 and a<2
False
>>> x= True
>>> x
True
>>> x= not x
>>> x
False
>>> x<3 or x<2
True
>>> a<2 or b<6
False
>>> a<2 or b<2
False
>>> a>2 or b<2
True
>>> a<2 or b>2
True
```

### #12 Number System Conversion in Python

* In this lecture we are discussing about Number System and its conversion:
* In programming, the number system is a way of representing numbers using different bases.
* The most commonly used number systems in programming are the decimal (base 10), binary (base 2), octal (base 8), and hexadecimal (base 16) systems.
```
a)Decimal system: This is the number system we use in our everyday lives. It uses 10 digits (0-9) to represent numbers.
b)Binary system: This system uses only two digits (0 and 1) to represent numbers. It is commonly 
used in computer systems because digital devices work with binary signals.
c)Octal system: This system uses 8 digits (0-7) to represent numbers. It's often used in computer programming 
because it's a compact way to represent binary numbers.
d)Hexadecimal system: This system uses 16 digits (0-9 and A-F) to represent numbers. It's commonly used in computer programming 
and web development to represent colors and memory addresses.
```

* Converting  different number systems:
```
Decimal to binary: Divide the decimal number by 2 and write down the remainder. Keep dividing by 2 and writing down the remainders until 
you get to 0 at quotient. Then, read the remainders in reverse order to get the binary number.
e.g 51
    2|51 |1
    2|25 |1
    2|12 |0
    2|6  |0
    2|3  |1
    2|1  |1
     |0  |1
reverse order: 110011
```
```
Binary to decimal: Multiply each digit in the binary number by the corresponding power of 2 
(starting with 2^0 on the right). Add up the results to get the decimal number.

e.g 11011
    2^4 2^3 2^2 2^1 2^0
    1*16 1*8 0*4 1*2 1*1
    16+8+0+2+1=27
It is Same for octal and hexadecimal(Not in this lecture but for your knowledge)
```
```
Decimal to octal: Divide the decimal number by 8 and write down the remainder. Keep dividing by 8 and 
writing down the remainders until you get to 0. Then, read the remainders in reverse order to get the 
octal number.
e.g 
    51
    8|51 |3
    8|6  |6
    8|0  |0
    reverse order: 360
```
```
Octal to decimal: Multiply each digit in the octal number by the corresponding power of 8 (starting with 8^0 on the right). 
Add up the results to get the decimal number.
e.g 
    360
    8^2 8^1 8^0
    3*64 6*8 0*1
    192+48+0=240
```
```
Decimal to hexadecimal: Divide the decimal number by 16 and write down the remainder. If the remainder is 
greater than 9, replace it with the corresponding letter (A-F). Keep dividing by 16 and writing down the remainders 
until you get to 0. Then, read the remainders in reverse order to get the hexadecimal number.
e.g 
    51
    16|51 |3
    16|3  |3
    16|0  |0
    reverse order: 33
```
```
Hexadecimal to decimal: Multiply each digit in the hexadecimal number by the corresponding power of 16 (starting with 16^0 on the right). 
If a digit is a letter, replace it with the corresponding value (A=10, B=11, etc.). Add up the results to get the decimal number.
e.g 
    33
    16^1 16^0
    3*16 3*1
    48+3=51
```
```
Only for Interest (Not in this lecture)
Converting from octal to binary and binary to octal can be done using a simple method.
Conversion from Octal to Binary:

To convert an octal number to binary, we can simply replace each digit in the octal number with its equivalent three-digit binary number. 
Here are the octal-to-binary conversions for each octal digit:
0 = 000
1 = 001
2 = 010
3 = 011
4 = 100
5 = 101
6 = 110
7 = 111
For example, to convert the octal number 725 to binary:
7 = 111
2 = 010
5 = 101
So, 725 in octal is equivalent to 111010101 in binary.
```
```
Conversion from Binary to Octal:
To convert a binary number to octal, you can group the binary digits into sets of three (starting from the right) 
and replace each set with its equivalent octal digit. Here are the binary-to-octal conversions for each set of three binary digits:
000 = 0
001 = 1
010 = 2
011 = 3
100 = 4
101 = 5
110 = 6
111 = 7
For example, to convert the binary number 101011011 to octal:
1 0 1   0 1 1    0 1 1
|- - - ||- - - | |- - - |
 5       3        3
we get 533 in octal.
```

* Use of method in python to direclty convert number system:
```
Decimal to binary: bin()
e.g 
    bin(51)
    '0b110011' # 0b represent binary formate
binary to decimal: int()
e.g 
    int('0b110011',2)
    51

Decimal to octal: oct()
e.g 
    oct(51)
    '0o63'  # 0o represent octal formate
octal to decimal: int()
e.g 
    int('0o63',8)
    51

Decimal to hexadecimal: hex()
e.g 
    hex(51)
    '0x33'  # 0x represent hexadecimal formate
hexadecimal to decimal: int()
e.g 
    int('0x33',16)
    51
```

![image](https://github.com/user-attachments/assets/82ea92a8-7b7d-419a-a118-a982f05dd9b9)
![image](https://github.com/user-attachments/assets/ed50da50-ca8d-4399-b5bf-735459e5c9a9)


### #13 IDLE Previous Command | Clear Screen

* In this lecture we are configure our idle:
```
-- we want to previous and next history
-- for that we can configure our idle 

just like in cmd suppose you use:
-- ipconfig , start , mkdir, help and many more command 
and you want to use previous command or next command:
for that 
-- you can use up arrow key and down arrow key

just like that we can configure our idle:

Step 1: open options 
step 2: open configure idle 
step 3: open keys 
step 4: scroll and go to history-previous and history-next
step 5: just click on get new keys for selection 
step 6: select up and down arrow key for history-previous and history-next
step 7: click on ok and close the idle 

now you can use up and down arrow key for previous and next command
```

### #14 Python BitWise Operators

* In this lecture we will learn:
* What are Bitwise operators in Python?
* Different types of bitwise operators
* How operations performed on bits
* Implementation of bitwise operations

```
#1
In bitwise operations, the integers are first converted into binary and then operations are performed by bitwise operators on each bit or corresponding pair of bits.
The result is returned in decimal format by the bitwise operators.
There are six types of binary operators:-
1. Complement (~)
2. And (&)
3. Or (|)
4. XOR (^)
5. Left Shift 
6. Right Shift 
```
```
#2
Complement operator is also known as tilde(~) operator.
Complement simply do the reverse of binary form. If a bit is 0 then it makes it 1 and vice-versa.
Reverse of each bit of a number returns the 1's complement.
We can store only positive numbers in our system and that's why we find the 2's complement of each negative number.
 2's complement = 1's complement +1
```
```
#3
-AND operator will return true if both the conditions are true while the OR operator will return true if at least one condition is true.
```
```
#4
XOR operator will return 1 or true when there is an odd number of 1 bit present in operations and if there is an even number of 1, then it will return 0.
```
```
#5
Leftshift operator shift bits on the left-hand side. The right-shift operator shifts bits on the right-hand side.
Leftshift add the bits while the right-side removes the bits.
```

![image](https://github.com/user-attachments/assets/fc20aad0-5cc5-4c48-a83b-daf1f59bc47e)

```
~12
-13
>>> ~15
-16
>>> 16
16
>>> 12&13
12
>>> 12or13
  File "<python-input-82>", line 1
    12or13
     ^
SyntaxError: invalid decimal literal
>>> 12|13
13
>>> 25 & 30
24
>>> #Compliment ~
>>> ~12
-13
>>> ~15
-16
>>> #AND
>>> 12&13
12
>>> 25&30
24
>>> #OR |
>>> 12|13
13
>>> #XOR ^
>>> 12^13
1
>>> 25^30
7
>>> #LeftShift
>>> 10<<2
40
>>>
>>>  #inleft 10=1010and add 2 (Zero) so 101000
>>> 10>>2
2
>>> #RightShift >>
>>> 10>>2
2
>>> #inright 10=1010and remove 2 digit so 10
```

### #15 Import Math Functions 

* In this lecture we are discussing about math function: 
* -- math module in Python provides a wide range of mathematical functions.
* -- math module is a built-in module in Python.
* -- math module is used to perform mathematical operations.
* -- math module is used to perform mathematical operations like square root, power, floor, ceil, etc. 

```
-- for using math module we have to import it first 
import math
-- then we can use math module function like math.sqrt(25) 
or
-- we can use alias name like m=math then we can use m. 
 m.sqrt(25) if we import math as m
or 
-- we can import only required function like from math import sqrt,pow
sqrt(25)
pow(2,3)
```
```
Here are some of the most commonly used ones methods of math module:

math.sqrt(x): Returns the square root of x.
math.pow(x, y): Returns x raised to the power y.
math.ceil(x): Returns the smallest integer greater than or equal to x.
math.floor(x): Returns the largest integer less than or equal to x.
math.exp(x): Returns the exponential value of x.
math.log(x[, base]): Returns the natural logarithm (base e) of x or the logarithm of x with the specified base.
math.sin(x), math.cos(x), math.tan(x): Returns the trigonometric sine, cosine, or tangent of x, respectively.
```
```
Here are some of the most commonly used ones attributes(constant) of math module:

math.pi: Returns the value of pi.
math.e: Returns the value of e.
math.inf: Returns a floating point positive infinity.
math.nan: Returns a floating point “not a number” (NaN) value.

using help function we can get all the information about math module
help(math)
```

```
 sprt(25)
Traceback (most recent call last):
  File "<python-input-104>", line 1, in <module>
    sprt(25)
    ^^^^
NameError: name 'sprt' is not defined
>>> #need to import file
>>> import math
>>> x=math.sqrt(25)
>>> x
5.0
>>> x=math.sqrt(15)
>>> x
3.872983346207417
>>> print(math.floor(2.9))
2
>>> print(math.ceil(2.9))
3
>>> 3**2
9
>>> print(math.power(3,2))
Traceback (most recent call last):
  File "<python-input-114>", line 1, in <module>
    print(math.power(3,2))
          ^^^^^^^^^^
AttributeError: module 'math' has no attribute 'power'
>>> print(math.pow(3,2))
9.0
>>> print(math.pi)
3.141592653589793
>>> print(math.e)
2.718281828459045
>>> import math as m
>>> math.sqrt(25)
5.0
>>> m.sqrt(25)
5.0
```
```
math.sqrt(25)
Traceback (most recent call last):
  File "<python-input-0>", line 1, in <module>
    math.sqrt(25)
    ^^^^
NameError: name 'math' is not defined. Did you forget to import 'math'?
>>> from math import sqrt,pow
>>> pow(4,5)
1024.0
>>> sqrt(64)
8.0
```

### #16 Working with PyCharm | Run | Debug | Trace | py file

* In this lecture we are discussing:
* #1 how to save file instead of running in idle console
* #2 how to run the file in terminal or command prompt 
* #3 use of pychram to run the code
* #4 how to debug the code in pycharm


* -- idle is interactive console 
* -- when you work on project you are not using console 
* -- you need to write on a file 
```
#1 how to save file instead of running in idle console
-- open idle
-- write the code
-- save the file e.g main.py , navin.py 
-- for python we have file extension with .py 
-- you can save the file anywhere
```
```
#2 how to run the file in terminal or command prompt or in idle using run button
a) using run button in idle
-- before runnig the code you need to save  
-- then you can run the code 
-- using run button which are available in idle 

b) using terminal or command prompt
-- navigate to folder where you have saved the file 
-- in terminal or command prompt 
write  python  file name
e.g python main.py
e.g python navin.py

----------
print("Hello") 
x=5 
y=6
z=x+y
print(z) 

save the file 
run the file
---------------
```
```
#3 use of pychram to run the code
-- you can use ide like pycharm:

-- first time 
-- click on create new project 
-- give the name of the project

-- then
click on create
click on create new file
give name MyCode 
write the code inside the file
------------
x=5
y=6
z=x+y
print(z)
--------------
save the file
go to run directly in pycharm 
click on run
```
```
#4 how to debug the code in pycharm
you can debug the code 
add breakpoint
go to run 
click on debug 
click on step over or f8 key

you can see the value of x,y,z in debug mode
```
* Run file from CMD
```
C:\Users\Admin>D:
D:\>cd _Study
D:\_Study>cd Python
D:\_Study\Python>python main.py
Hello
D:\_Study\Python>
```

### #17 Swap 2 Variables

* In this lecture we are discussing about different ways to swap two numbers:
* -- suppose we have two variables a and b and we want to swap the value of a and b
* -- we can do this by directly assigning the value of b to a and a to b lead to loose of value of a and b 
* -- we can do this by using temp variable
* -- we can do this by using xor operator
* -- we can do this by using python technique

```
directly assigning leads to loose of value
a=5
b=6
a=b  
print(a)
6
print(b)
6
a=5 # resign the value of a to 5
```
```
use temp variable for swapping
temp=a
a=b
b=temp
print(a)
6
print(b)
5

[#without](https://www.youtube.com/hashtag/without) using third variable we can swap the value
a=a+b
b=a-b
a=a-b
 
print(a)
5
print(b)
6

[#use](https://www.youtube.com/hashtag/use) of xor operator for swapping
a=a^b
b=a^b
a=a^b
print(a)
6
print(b)
5
```
```
in python we have another technique
a,b=b,a
print(a)
5
print(b)
6
```

### #19 User input in Python | Command Line Input

* In this lecture we are discussing about:
* How to get user input
* input function
* printing input message
* Type of input data
* When to use index value
* eval function
* Passing values from command line
* Argument line input

```
#1 How to get user input
-- Getting user input in Python is straightforward. You can use the input() function 
to get input from the user. The input function takes a single argument, which is the 
prompt message displayed to the user.

e.g
name = input("Please enter your name: ")
x=input("Enter first number: ");
y=input("Enter second number: ");
z=x+y;
print(z);
```

```
x=input("1= ")
y=input("2= ")
z=x+y
print(z)
```
* **Output**

![image](https://github.com/user-attachments/assets/bcd0ceca-0042-4062-becc-fddf2375260e)
```
#2 input function 
-- In Python, the input() function is used to accept user input from the command line or console.
name=input("Enter your name:");
print(name);
-- In this example, the input() function prompts the user to enter their name. Whatever the user types 
in response is stored in the name variable.
-- Note that the input() function always returns a string, so if we want to use the user's input as a number, 
we'll need to convert it using the appropriate type-casting function (e.g., int() for integers or float() for 
floating-point numbers).
```
```
#3 Types of input data
-- The input() function always returns a string, regardless of what the user enters. 
we may need to convert the input to a different data type if you want to perform calculations or other operations on it.

e.g
x=input("Enter first number: ");
a=int(x);
the input entered by the user is converted to an integer using the int() function in this example.
```

#4 when to use index value 
-- If you want to get a single character from the user, we can use the input() function and index the result.
e.g
ch=input('enter a character: ');
print(ch[0])

ch=input('enter a character: ')[0];
print(ch);
```
```
#5 eval function
eval function
-- The eval() function in Python is used to evaluate an expression entered by the user as a string. 
The eval() function returns the result of the expression as a value.

e.g
x=eval(input("Enter an expression: "));
typeOf = type(x);
print(typeOf);
```
```
#6
Passing values from command line
-- sys module provides access to any command-line arguments via the sys.argv list. 
we can pass arguments to a Python script from the command line using the sys.argv list. 
The first argument in the list is always the name of the script itself.

suppose we have a file named Mycode.py
in file we have written code
import sys  # without this line you will get error
x=sys.argv[1];
y=sys.argv[2];
z=x+y;
print(z);

in command line we have to run this file
[#python3](https://www.youtube.com/hashtag/python3) Mycode.py 9 5
            0      1 2

Note: Mycode is count as 0th argument
      9 is count as 1st argument
      5 is count as 2nd argument
```
```
x=input("1= ")
y=input("2= ")
z=x+y
print(z)
```
* **Output**

![image](https://github.com/user-attachments/assets/bcd0ceca-0042-4062-becc-fddf2375260e)
```


```
x=input("1= ")
a=int(x)
y=input("2= ")
b=int(y)
z=a+b
print(z)
```

* **Output**

![image](https://github.com/user-attachments/assets/1c81b318-600e-4122-872b-b617d3b5621c)

```
x=int(input("1= "))
y=int(input("2= "))
z=x+y
print(z)
```
* **Output**

![image](https://github.com/user-attachments/assets/06f001d2-3d83-41f8-911e-999deae32f74)

```
ch= input("char = ")
print(ch)
```
* **Output** (Multiple(Called String &S ingle)
![image](https://github.com/user-attachments/assets/34023461-b91f-4440-9f77-cd0a1c63ed72)
* &
![image](https://github.com/user-attachments/assets/5106df2e-e45b-4031-9a29-546fb7251776)

* What if we want single char
```
ch= input("char = ")
print(ch[0])
```
* **Output**

![image](https://github.com/user-attachments/assets/f9b64767-ec90-4813-92f8-b32100cf734d)

```
ch= input("char = ")
print(ch[1])
```
* **Output**

![image](https://github.com/user-attachments/assets/f5f01a68-c0a6-481b-b9c9-d66e7bac1166)

```
ch= input("char = ")[0]
print(ch)
```
* **Output**

![image](https://github.com/user-attachments/assets/8c4a8f97-5e8a-4db3-a2d0-7e87a4c96af6)

```
ch= eval(input('val'))
print(ch)
```
* **Output**

![image](https://github.com/user-attachments/assets/dae5e701-37c9-4991-95cb-ab81d43d4721)

* For cmd output
```
x=int(input("1= "))
y=int(input("2= "))
z=x+y
print(z)
```
* **Output**

![image](https://github.com/user-attachments/assets/09163c63-ba75-4f4b-9554-ae795dcaf942)

```
import sys

x=int(sys.argv[1])
y=int(sys.argv[2])
z=x+y
print(z)
```
* **Output**

![image](https://github.com/user-attachments/assets/a15ddf32-e756-4e21-b1ea-fd5a88fa1111)


### #19 If Elif Else Statement

* In this lecture we will learn:
* Different units of a CPU
* Conditional statements in Python
* If and Else statements
* Execution of conditional blocks
* What is Indentation in Python?
* Nested if and else statements
* if, elif and else statements

```
#1
CPU has three parts: CU (Control Unit), ALU ( Arithmetic Logic Unit) and MU ( Memory unit).
MU is used to store variables and data.
ALU has two parts:
1. AU - Arithmetic Unit ( it performs mathematical calculations)
2. LU - Logical Unit ( it makes a computer think something)
```
```
#2
If statement:-
In programming, we have to apply conditions as per the logic of the code. In python, conditions can be applied through the if keyword.
Use of the if keyword specifies the flow of execution of the code.
Based on the condition of the problem statement, if keyword helps to decide which set of statements should be executed.
Syntax:-
 if (condition):
  statement;
The statements of the if block will be executed only when the condition of the if statement is true. If the condition is false then it will skip the execution of statements present inside the if block.
If consists of a block where you can write multiple statements. In python, it is also known as Suite.
```
```
#2
Indentation:-
In Python, we have to follow certain indentations that specify the conditions that are present inside a certain block.
Indentation simply means a certain number of spaces at the beginning of a code line.
Indentation increases the readability of the code.
```
```
#3
Else block:-
We can also use multiple if blocks in a code.
Multiple uses of the if block decrease the efficiency of a code as the condition will be checked again and again in each if block.
To make the code efficient, we use the else block. 
If the condition of the if block is true then the else block will be skipped. And if the condition of the if block is false then the else block will be checked and executed.
```
```
#4
Nested if and else statements:-
Nested if and else statements are also allowed in Python. 
if statement can also be checked inside other if statement. This conditional statement is called a nested if statement.
In nested, the inner if condition will be checked only if the outer if condition is true and that helps to see multiple conditions to be satisfied.
Round brackets for putting a condition in the if statement is optional. 
```
```
#5 
if, elif and else statements:-
elif stands for if-else.
The if-elif statement is a shortcut of if..else chain.
If the if condition s false, then the condition inside the elif will be checked and executed.
While using if-elif statement at the end else block is added that will be executed when none of the above if-elif statements is true.
```

```
x=8
r=x%2

if r==0:
    print("Even")

print("OK") // As this print is not in line with the above print so this is not considered of if print park
```

* **Output**

![image](https://github.com/user-attachments/assets/6d4cafe3-4251-4c2f-b75d-afdc1796f458)

```
x=8
r=x%2

if r==0:
    print("Even")
    if x>5:
        print("Yes")
    else:
        print("No")
else:
    print("Odd")

print("OK")
```
* **Output**

![image](https://github.com/user-attachments/assets/2660b0a9-408c-458e-9018-06ee11e2e19d)

```
x=2
if x==1:
    print("One")
elif x==2:
    print("Two")
elif x==3:
    print("Three")
else:
    print("Wrong Input")
```

### #While Loop

* In this lecture, we will learn:
* Loops in Python language
* What is the use of loops?
* While loop and its implementation
* Syntax of the while loop
* Nested while loops in Python
* What is the 'end' parameter in Python?

```
#1
We can execute a statement multiple times, by using the loops.
There are two types of a loop:
1. For loop
2. While loop

In the while loop, we need a counter to count the number of times, a statement can be executed.
We also have to put a condition in a while loop to repeat a statement until the given condition is satisfied.
The while Loop. With the while loop, we can execute a set of statements as long as a condition is true.
When the condition becomes false, the line immediately after the loop in the program is executed.
The value of the counter will increase or decrease until the condition gets false.
```
```
#2
Syntax of the while loop:-
 counter variable
 while (condition):
  statements;
  incrementation/ decrementation

So, there must be three things in a while loop:-
1. Initialization
2. Condition
3. Increment / Decrement
Nested while loops can also be used in Python.
Nested while loop simply means that a loop inside another loop.
```
```
#3
To print the values in the same, we use (end=" "). The value will not come in the new line after using it.
Passing the whitespace to the end parameter (end=' ') indicates that the end character has to be identified by whitespace and not a new line.
```

```
i=1
while i<=5:
    print("Hi")
    j=1
    while j<=4:
        print("Hello")
        j=j+1
    i=i+1
    # Means first check outer loop then go inside and 
    # look of inner loop till it gets false and then 
    # again outer 1 time and then whole inner
```

* **Output**

![image](https://github.com/user-attachments/assets/be5269d7-f966-4e17-97b0-0b3799f7ef19)

```
i=1
while i<=5:
    print("Hi",end="")
    j=1
    while j<=4:
        print("Hello",end="")
        j=j+1
    i=i+1
    print()
    # Means first check outer loop then go inside and
    # look of inner loop till it gets false and then
    # again outer 1 time and then whole inner
```

* **Output**

![image](https://github.com/user-attachments/assets/c7ea67e7-512f-471d-9a7b-c4eb82badca7)

```
 i=1
j = 1
while i<=5:
    print("Hi ",end="")
    # end use to dont give a new line

    while j<=4:
        print("Hello ",end="")
        j=j+1
    i=i+1
    print()
    # Means first check outer loop then go inside and
    # look of inner loop till it gets false and then
    # again outer 1 time and then whole inner
```

* **Output**

![image](https://github.com/user-attachments/assets/244e4b9c-a6cc-456d-a297-e8c40a586957)

````
i=1
while i<=5:
    print("Hi ",end="")
    # end use to dont give a new line
    j=1
    while j<=4:
        print("Hello ",end="")
        j=j+1
    i=i+1
    print()
    # Means first check outer loop then go inside and
    # look of inner loop till it gets false and then
    # again outer 1 time and then whole inner
```
* **Output**

![image](https://github.com/user-attachments/assets/b9aa5955-6485-4ee4-8180-55b79d36da48)

* Assignment
* Q - write a code in python to print 1 to 100 and skip the number which are divisible by 3 or 5 using while loop

```
n=int(input("Enter = "))
i=1

while(i<=n):
    if i % 3 !=0 and i % 5 !=0:
        print(i)
    i=i+1
```
* **Output**

![image](https://github.com/user-attachments/assets/b3c54e94-8b93-4ce2-ae49-c8aea49b8fcf)

* Q - Pattern
```
####
####
####
####
```
```
n=int(input("Enter = "))
i=1

while i<=n:
        print("#",end="")
        j=1
        while j<n:
            print("#",end="")
            j=j+1


        i=i+1
        print()
```

* **Output**

![image](https://github.com/user-attachments/assets/f901180b-8443-4cd5-af5b-07f2692faee3)


### #21 For Loop


* In this lecture we are discussing about:
* #1 break 
* #2 continue
* #3 pass 

* In Python, break, continue, and pass are control flow statements that are used to
* alter the normal flow of execution in a loop or conditional statement.

```
#1
break: The break statement is used to terminate a loop prematurely when a certain condition is met. 
Once the break statement is encountered inside a loop, the loop is immediately terminated and the program continues 
with the next statement after the loop.

for i in range(1, 6):
    if i == 3:
        break
    print(i)

output:
1
2
```
```
#2
continue: The continue statement is used to skip the current iteration of a loop and move on to the next iteration, 
without executing the remaining code in the loop for the current iteration.

for i in range(1, 6):
    if i == 3:
        continue
    print(i)

output:
1
2
4
5
```
```
#3
pass: The pass statement is a placeholder statement that is used to indicate that no action should be taken. It is often used 
as a placeholder when writing code that will be filled in later.

for i in range(1, 6):
    if i == 3:
        pass
    else:
        print(i)

output:
1
2
4
5
```

![image](https://github.com/user-attachments/assets/fc70b76d-b031-4c86-b6cf-2bf6b37bdf9e)

![image](https://github.com/user-attachments/assets/ff2d4553-007c-4c58-aefa-1031dde3b56b)

![image](https://github.com/user-attachments/assets/c0a96a3a-b03e-4f5c-9b98-59aed5264729)

![image](https://github.com/user-attachments/assets/5ed11a1e-bd23-435e-80bd-ac43e95066ae)

![image](https://github.com/user-attachments/assets/d0333d52-ddd0-4240-a016-352e9c5e4189)





