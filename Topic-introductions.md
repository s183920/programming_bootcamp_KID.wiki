## Table of contents

- [Variables and data types](#variables-and-data-types)
- [Conditional statements and loops](#conditional-statements-and-loops)
- [Functions and modules](#functions-and-modules)
- [Data structures](#data-structures)
- [Libraries](#libraries)
- [Plotting](#plotting)
- [Object-oriented programming (OOP)](#object-oriented-programming-oop)
- [Advanced topics](#advanced-topics)
  - [Git](#git)
  - [Args and kwargs](#args-and-kwargs)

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

## Libraries

## Plotting

## Object-oriented programming (OOP)

## Advanced topics

### Git

### Debuggers

### Args and kwargs

### Virtual environments
