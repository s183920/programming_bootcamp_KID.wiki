# Python Cheat Sheet
## Basic Concepts

### Comments
Use comments to add explanations in your code.
```python
# This is a single-line comment

"""
This is a multi-line comment.
You can write multiple lines here.
"""
```

### Variables
Variables store data. They don't need explicit types.
```python
name = "Alice"     <!-- String -->
age = 25           <!-- Integer -->
height = 5.8       <!-- Float -->
is_student = True  <!-- Boolean -->
```

### Data Types
Common data types in Python.
```python
<!-- Integers -->
number = 10

<!-- Floating-point Numbers -->
pi = 3.14

<!-- Strings -->
message = "Hello, World!"

<!-- Booleans -->
is_valid = True
```
### Print
Print output to the console.
```python
print("Hello, World!")
```

## Control Flow
### Conditional Statements
Execute different code based on conditions.

```python
if condition:
    <!-- code -->
elif another_condition:
    <!-- code -->
else:
    <!-- code -->
```


### Loops
Repeat code multiple times.
```python
<!-- For Loop -->
for item in iterable:
    <!-- code -->

<!-- While Loop -->
while condition:
    <!-- code -->
```
You can use the command `break` to break out of a loop.

## Lists
### Create a List
Lists store sequences of elements.
```python
fruits = ["apple", "banana", "orange"]
```

### Access Elements
Access elements using indices.
```python
first_fruit = fruits[0]  <!-- "apple" -->
```

### Modify Elements
Change elements in the list.

```python
fruits[1] = "grape"
```

### List Methods
Methods for manipulating lists.
```python
fruits.append("kiwi")
fruits.remove("orange")
```

## Functions
### Define a Function
Functions encapsulate code for reuse.
```python
def greet(name):
    return "Hello, " + name
```

### Call a Function
Call the function with arguments.
```python
message = greet("Alice")  <!-- "Hello, Alice" -->
```

## Strings
### Create a String
Strings are sequences of characters.
```python
text = "Python Programming"
```

### String Concatenation
Combine strings using concatenation.
```python
greeting = "Hello, " + text
```
### String Methods
Methods to manipulate strings.
```python
length = len(text)            <!-- Length of the string -->
uppercase = text.upper()      <!-- Convert to uppercase -->
lowercase = text.lower()      <!-- Convert to lowercase -->
capitalized = text.capitalize()  <!-- Capitalize the first letter -->
title_case = text.title()     <!-- Capitalize each word -->
```
### String Slicing
Access specific parts of the string.
```python
substring = text[7:18]       <!-- "Programming" -->
```

### Check Substring
Check if a substring is present.
```python
contains_py = "Python" in text   <!-- True -->
```
### Replace Substring
Replace parts of the string.
```python
new_text = text.replace("Python", "Java")   <!-- "Java Programming" -->
```

### Formatting Strings
Insert values into a string.
```python
name = "Alice"
age = 25
info = `My name is ${name} and I am ${age} years old.`
```

## Libraries
### Import a Library
Import libraries to use their functions.
```python
import math
```
### Using Library Functions
Use functions from the imported library.
```python
sqrt = math.sqrt(16)  <!-- Calculate the square root -->
```