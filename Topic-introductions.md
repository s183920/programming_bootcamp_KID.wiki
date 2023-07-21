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

## Variables and data types

As a first-time Python programmer, understanding variables and data types is crucial to start your programming journey. Variables are like containers that hold data, and data types define the type of data that can be stored in these containers. Python is a dynamically-typed language, meaning you don't need to explicitly declare the data type of a variable before using it.

Let's explore variables and the commonly used data types in Python:

### Variables

In Python, you can create a variable simply by assigning a value to it. For example:

```python
message = "Hello, world!"
```

Here, we created a variable called `message` and assigned the string value `"Hello, world!"` to it. The variable `message` now holds the text "Hello, world!".

Variables can store various types of data, including numbers, strings, lists, dictionaries, and more. The data type of a variable is determined by the value it holds.

### Common Data Types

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

## Conditional statements and loops

## Functions and modules

## Data structures

## Libraries

## Plotting

## Object-oriented programming (OOP)

## Advanced topics

### Git

### Debuggers

### Args and kwargs

### Virtual environments
