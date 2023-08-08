## Table of contents

- [Variables and data types/structures](#variables-and-data-typesstructures)
  - [Variables](#variables)
  - [Common Data Types/Structures](#common-data-typesstructures)
  - [Type Function](#type-function)
  - [Type Conversion (Type Casting)](#type-conversion-type-casting)
- [Conditional statements](#conditional-statements)
- [Loops](#loops)
  - [For loops](#for-loops)
  - [While loops](#while-loops)
  - [Control flow statements](#control-flow-statements)
- [Functions and modules](#functions-and-modules)
  - [Functions](#functions)
  - [Modules](#modules)
- [Libraries](#libraries)
  - [Standard Library](#standard-library)
  - [Third-Party Libraries](#third-party-libraries)
  - [Installing External Libraries](#installing-external-libraries)
  - [Import aliasing](#import-aliasing)
- [Object-oriented programming (OOP) (Advanced)](#object-oriented-programming-oop-advanced)
  - [Key Concepts of OOP](#key-concepts-of-oop)
  - [Defining a Class and Creating Objects](#defining-a-class-and-creating-objects)

## Variables and data types/structures

As a first-time Python programmer, understanding variables and data types is crucial to start your programming journey. Variables are like containers that hold data, and data types define the type of data that can be stored in these containers. Python is a dynamically-typed language, meaning you don't need to explicitly declare the data type of a variable before using it.

Let's explore variables and the commonly used data types in Python:

### Variables

In Python, you can create a variable simply by assigning a value to it. For example:

```python
message = "Hello, world!"
```

Here, we created a variable called `message` and assigned the string value `"Hello, world!"` to it. The variable `message` now holds the text "Hello, world!".

Variables can store various types of data, including numbers, strings, lists, dictionaries, and more. The data type of a variable is determined by the value it holds.

### Common Data Types/Structures

1. **Numeric Types**:
   - `int`: Integers, such as 1, -5, or 1000.
   - `float`: Floating-point numbers, with decimal points, like 3.14 or -0.5.
   - `complex`: Complex numbers, like 2 + 3j, where j represents the imaginary unit.

2. **Strings**:
   - A sequence of characters enclosed in single (' ') or double (" ") quotes.
   - Example: `name = "John"`

3. **Boolean**:
   - Represents either `True` or `False`.
   - Useful for making decisions and comparisons.

4. **Lists**:
   - Ordered collection of elements, enclosed in square brackets `[ ]`.
   - Example: `numbers = [1, 2, 3, 4, 5]`

5. **Tuples**:
   - Similar to lists but enclosed in parentheses `( )`.
   - Tuples are immutable, meaning their elements cannot be changed once defined.

6. **Dictionaries**:
   - Collection of key-value pairs, enclosed in curly braces `{ }`.
   - Example: `person = {"name": "John", "age": 30, "city": "New York"}`

7. **Sets**:
   - Unordered collection of unique elements, enclosed in curly braces `{ }`.
   - Example: `unique_numbers = {1, 2, 3, 4, 5}`

The last 4 are denoted data structures, as they structure multiple values in an organized way.

### Type Function

To determine the data type of a variable, you can use the built-in `type()` function:

```python
age = 25
print(type(age))  # Output: <class 'int'>
```

### Type Conversion (Type Casting)

You can convert one data type to another using type casting functions like `int()`, `float()`, `str()`, etc.

```python
num_str = "5"
num_int = int(num_str)
print(num_int)  # Output: 5
```

Understanding variables and data types is foundational to Python programming. With these concepts, you can start manipulating data and building more complex programs. As you progress, you'll encounter additional data types and learn how to work with them effectively. Happy coding! 🐍

## Conditional statements

Conditional statements in Python allow you to make decisions in your code based on certain conditions. These conditions evaluate as either `True` or `False`, and depending on the result, different blocks of code will be executed. The most common conditional statement in Python is the `if` statement, but there are also `elif` and `else` clauses that provide additional functionality.

The basic syntax of an `if` statement is as follows:

```python
if condition:
    # Code to be executed if the condition is True
```

Here's a simple example:

```python
age = 20

if age >= 18:
    print("You are an adult.")
```

In this example, if the `age` variable is greater than or equal to 18, the message "You are an adult." will be printed.

If you want to handle multiple conditions, you can use `elif` (short for "else if"):

```python
age = 20

if age < 13:
    print("You are a child.")
elif age < 18:
    print("You are a teenager.")
else:
    print("You are an adult.")
```

In this example, different messages will be printed based on the value of the `age` variable.

## Loops
Loops in Python allow you to repeatedly execute a block of code until a certain condition is met. They help you avoid writing the same code multiple times, making your programs more efficient and concise. Python supports two types of loops: `for` loops and `while` loops.

### For loops
A `for` loop can be used to go through a range of known numbers. Here you typically use a counter to identify which iteration you are currently executing. The syntax is

```python
for i in range(10):
    print("This is iteration " + str(i))
```

where the variable `i` goes through all the numbers from 0 to 9 since Python is [zero-indexed](https://en.wikipedia.org/wiki/Zero-based_numbering)

Another version of the `for` loop is used to iterate over a sequence (such as a list, tuple, string, etc.) and execute the code block for each item in the sequence. The basic syntax of a `for` loop is through a sequence is:

```python
for item in sequence:
    # Code to be executed for each item in the sequence
```

Here's a simple example of a `for` loop:

```python
fruits = ["apple", "banana", "orange"]

for fruit in fruits:
    print(fruit)
```

This loop will iterate over the `fruits` list and print each fruit on a new line.

The two types of for loops can be combined by using the `enumerate` function

```python
fruits = ["apple", "banana", "orange"]

for i, fruit in enumerate(fruits):
    print("Item number " + str(i+1) + " is a " + fruit)
```

### While loops
A `while` loop is used to repeatedly execute a code block as long as a given condition is True. The basic syntax of a `while` loop is:

```python
while condition:
    # Code to be executed as long as the condition is True
```

Here's a simple example of a `while` loop:

```python
count = 1

while count <= 5:
    print(count)
    count += 1 #the same as `count = count + 1`
```

This loop will print the numbers from 1 to 5, incrementing the `count` variable in each iteration.

Be cautious with `while` loops, as they can potentially lead to infinite loops if the condition never becomes False. Always ensure there's a way for the condition to become False at some point to avoid this issue.

### Control flow statements

Loop statements are words that can be inserted into a loop and have a special effect on how the loop proceeds. The most used statements are `break`, `pass`, and `continue`.

#### `break` statement
The `break` statement is used inside loops (both `for` and `while`) to prematurely exit the loop when a certain condition is met. It allows you to stop the loop's execution and proceed with the rest of the code outside the loop. Here's an example:

```python
numbers = [1, 2, 3, 4, 5]

for num in numbers:
    if num == 3:
        print("Number 3 found. Loop will break now.")
        break
    print(num)
```

Output:
```
1
2
Number 3 found. Loop will break now.
```

In this example, when the loop encounters the number `3`, the `break` statement is executed, and the loop terminates immediately.

#### `pass` statement
The `pass` statement is a null operation in Python. It doesn't do anything when executed and acts as a placeholder where syntactically some code is required but you don't want any specific behavior. It's often used during development when you plan to implement certain parts of the code later. Here's an example:

```python
for i in range(5):
    if i == 2:
        pass
    else:
        print(i)
```

Output:
```
0
1
3
4
```

In this example, when the loop encounters `i == 2`, the `pass` statement is executed, effectively doing nothing. The loop continues to execute for other values of `i`.

#### `continue` statement
The `continue` statement is used inside loops to skip the remaining code in the loop for the current iteration and move on to the next iteration. It allows you to selectively skip certain elements or cases in the loop. Here's an example:

```python
numbers = [1, 2, 3, 4, 5]

for num in numbers:
    if num % 2 == 0:
        continue
    print(str(num) + " is an odd number.")
```

Output:
```
1 is an odd number.
3 is an odd number.
5 is an odd number.
```

In this example, when the loop encounters an even number, the `continue` statement is executed, and the `print` statement is skipped for that iteration, moving on to the next number.

These are some of the useful control flow statements in Python that allow you to manipulate loops and make decisions based on conditions. Understanding and using them effectively can greatly enhance your ability to control the flow of your Python programs.


## Functions and modules

In Python, functions and modules are essential building blocks that enhance code organization, reusability, and maintainability. They allow programmers to divide their code into smaller, manageable pieces, making it easier to understand, debug, and extend. Let's take a closer look at functions and modules:

### Functions
A function is a block of organized, reusable code that performs a specific task. Functions are designed to take some input, process it, and produce an output. They enable you to encapsulate a piece of functionality and execute it whenever needed, without having to rewrite the code each time.

Creating a function in Python involves defining its structure using the `def` keyword, followed by the function name, parameters (if any), and a block of code within the function's body.

Here's a simple example of a function that calculates the square of a number:

```python
def square(number):
    result = number ** 2
    return result
```

In this example, we define a function called `square` that takes one parameter (`number`). It calculates the square of the input number and returns the result using the `return` statement.

To call the function and use its result, you simply use the function name with the required arguments:

```python
num = 5
result = square(num)
print(f"The square of {num} is {result}.")
```

Output:
```
The square of 5 is 25.
```

As a rule of thumb, if you copy a segment of code without changing it, you should move it into a function instead

### Modules
A module in Python is a file containing Python definitions and statements. These modules can be imported into other Python programs, allowing you to reuse code across multiple projects or separate parts of the same project. Modules can contain functions, classes, and variables, making them powerful tools for code organization and sharing.

Python comes with a rich standard library that includes numerous modules for various tasks. Additionally, you can create your own custom modules to group related functions and classes.

Let's see an example of using a built-in module called `math`:

```python
import math

radius = 5
circumference = 2 * math.pi * radius
print(f"The circumference of a circle with radius {radius} is {circumference}.")
```

Output:
```
The circumference of a circle with radius 5 is 31.41592653589793.
```

In this example, we import the `math` module and use its `pi` constant to calculate the circumference of a circle.

To create your custom module, you can simply write your functions and classes in a separate `.py` file and then import that file as a module in other Python scripts.

```python
# custom_module.py
def greet(name):
    return f"Hello, {name}!"

# main.py
import custom_module

message = custom_module.greet("John")
print(message)
```

Output:
```
Hello, John!
```

Functions and modules are fundamental concepts in Python that significantly contribute to code modularity, maintainability, and reusability. Embracing these concepts will lead to more efficient and organized Python programming.

## Libraries

In Python, a library refers to a collection of pre-written and pre-compiled code modules that provide a set of functionalities and tools to simplify the development process. Libraries save developers significant time and effort by offering ready-made solutions to common problems, allowing them to focus on higher-level logic and creativity. Python boasts a rich ecosystem of libraries, both in the standard library that comes with Python itself and external third-party libraries created by the community.

### Standard Library
Python's standard library is a comprehensive collection of modules and packages that come bundled with the Python interpreter (meaning you don't have to install anything). These modules cover a wide range of functionalities, including string processing, mathematical operations, file handling, networking, regular expressions, and more. The standard library is available with every Python installation, making it readily accessible without the need for additional downloads or installations.

To use a module from the standard library, you simply need to import it into your Python script:

```python
import math

result = math.sqrt(25)
print(f"The square root of 25 is {result}.")
```

Output:
```
The square root of 25 is 5.0.
```

In this example, we import the `math` module from the standard library and use its `sqrt()` function to calculate the square root of 25.

### Third-Party Libraries
Beyond the standard library, Python's community has developed a vast array of third-party libraries to cater to various specialized needs. These libraries are maintained and contributed by developers worldwide, and they cover a wide range of domains such as web development, data science, machine learning, game development, and more.

One of the most popular third-party libraries is NumPy (Numerical Python). NumPy is a powerful and widely-used library in Python for numerical computing. It provides support for large, multi-dimensional arrays and matrices, as well as a collection of functions to perform mathematical operations on these arrays efficiently. NumPy is a fundamental library for data analysis, scientific computing, machine learning, and much more.

### Installing External Libraries
To use third-party libraries, you first need to install them. Python's package manager, `pip`, allows you to easily install and manage external packages. You can install a library using the following command:

```
pip install <library_name>
```

For example, to install the `numpy` library, you would run:

```
pip install numpy
```

Once installed, you can import and use the library in your Python scripts. 

### Import aliasing
Since it can be very tedious to type package names in front of the function you want to use, we will typically use the `as` statement to give the library a shorter name. For NumPy the convention is to import it as `np`

```python
import numpy as np
```


We can now reference the NumPy package by simply replacing it with `np`

```python
import numpy as np

result = np.sqrt(25)
print(f"The square root of 25 is {result}.")
```

Output:
```
The square root of 25 is 5.0.
```

## Object-oriented programming (OOP) (Advanced)

This is a very brief introduction to Object-Oriented programming and can easily be skipped if you find it too complex. If you find it confusing but still want to dive into it, we suggest using ChatGPT and Google to look up further explanations and examples of the concepts.

Object-Oriented Programming (OOP) is a programming paradigm that revolves around the concept of "objects" as the fundamental building blocks of a program. It provides a powerful and flexible way to structure code by organizing data and behavior into self-contained units called classes. OOP promotes the idea of modeling real-world entities and their interactions within the program, making it easier to understand, maintain, and extend complex software systems.

In Python, OOP is fully supported, and it's one of the essential features of the language. Understanding OOP concepts is crucial for writing efficient, modular, and scalable Python programs.

### Key Concepts of OOP

1. **Classes and Objects:** A class is a blueprint or template for creating objects, while an object is an instance of a class. A class defines the properties (attributes) and behaviors (methods) that its objects will have. E.g. we could create a class for all new KID students and then each one of you would be instances sharing the most basic attributes.

2. **Encapsulation:** Encapsulation refers to the bundling of data and methods within a class, making the data inaccessible to the outside world directly. Instead, interactions with the data are performed through methods, ensuring data integrity and encapsulating the internal workings of the class.

3. **Inheritance:** Inheritance allows a new class (subclass) to inherit the properties and behaviors of an existing class (superclass). Subclasses can extend or override the functionality of their superclass, promoting code reuse and hierarchy.

4. **Polymorphism:** Polymorphism enables objects of different classes to be treated as objects of a common superclass, allowing flexibility in method implementation. This concept allows for code that can work with different types of objects in a uniform way.

### Defining a Class and Creating Objects

In Python, you define a class using the `class` keyword. Here's a simple example of a `Person` class with some attributes and methods:

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def greet(self):
        return f"Hello, my name is {self.name} and I am {self.age} years old."
```

To create objects (instances) of the `Person` class, you call the class as if it were a function:

```python
person1 = Person("Alice", 30)
person2 = Person("Bob", 25)

print(person1.greet())  # Output: Hello, my name is Alice and I am 30 years old.
print(person2.greet())  # Output: Hello, my name is Bob and I am 25 years old.
```

**Inheritance:**

With inheritance, you can create a new class (subclass) that inherits the properties and methods of an existing class (superclass). Here's an example of a `Student` class inheriting from the `Person` class:

```python
class Student(Person):
    def __init__(self, name, age, student_id):
        super().__init__(name, age)
        self.student_id = student_id

    def study(self, subject):
        return f"{self.name} is studying {subject} as a student."
```

Now, the `Student` class has access to both the attributes and methods of the `Person` class:

```python
student = Student("John", 20, "12345")
print(student.greet())     # Output: Hello, my name is John and I am 20 years old.
print(student.study("Math"))  # Output: John is studying Math as a student.
```

