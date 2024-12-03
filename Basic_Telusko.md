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
Set never follows the sequence.
When we print the set, then the sequence of values in output will be different from the sequence of input.
Duplicate values present in a set will be printed only once in an output.
Set uses the concept of Hash. Hash is used to improve the performance as it fetches the values as fast as possible.
Indexing is not supported in sets as it does not follow sequencing.
Values can not be changed in a set also because index value is not supported.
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

### #7 Dictionary in Python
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

