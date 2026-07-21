---

# Table of Contents (Part 2)

15. Modules & Packages
16. File Handling
17. Exception Handling
18. Object-Oriented Programming
19. Iterators
20. Generators
21. Decorators
22. Context Managers
23. Type Hinting
24. Async Programming

---

# Modules & Packages

## Importing Modules

```python
import math

print(math.sqrt(25))
```

Import specific objects:

```python
from math import sqrt

print(sqrt(25))
```

Import with alias:

```python
import numpy as np
```

Import multiple:

```python
from math import sin, cos
```

Avoid:

```python
from math import *
```

---

## Creating Your Own Module

```
project/

├── main.py
└── utils.py
```

utils.py

```python
def greet(name):
    return f"Hello {name}"
```

main.py

```python
from utils import greet

print(greet("Adam"))
```

---

## Packages

A package is simply a directory containing Python modules.

Example:

```
app/

├── __init__.py
├── database.py
├── models.py
├── routes.py
└── services.py
```

---

## Useful Module Attributes

```python
__name__

__file__

__doc__
```

---

# File Handling

## Opening Files

```python
file = open("data.txt")
```

Recommended:

```python
with open("data.txt") as file:
    print(file.read())
```

---

## Modes

| Mode | Meaning |
|------|----------|
| r | Read |
| w | Write |
| a | Append |
| x | Create |
| b | Binary |
| t | Text |

Examples:

```python
open("file.txt", "r")

open("file.txt", "w")

open("file.txt", "a")
```

---

## Reading

```python
file.read()

file.readline()

file.readlines()
```

---

## Writing

```python
with open("test.txt", "w") as file:
    file.write("Hello")
```

Append:

```python
with open("test.txt", "a") as file:
    file.write("\nWorld")
```

---

## pathlib (Recommended)

```python
from pathlib import Path

path = Path("data.txt")

print(path.exists())
```

Read text:

```python
path.read_text()
```

Write text:

```python
path.write_text("Hello")
```

---

# Exception Handling

## try / except

```python
try:
    x = 10 / 0
except ZeroDivisionError:
    print("Cannot divide by zero")
```

---

## Multiple Exceptions

```python
try:
    ...
except ValueError:
    ...
except TypeError:
    ...
```

---

## Catch All

```python
except Exception as e:
    print(e)
```

---

## else

```python
try:
    ...
except:
    ...
else:
    print("Success")
```

---

## finally

```python
try:
    ...
finally:
    print("Always executes")
```

---

## Raise Exception

```python
raise ValueError("Invalid age")
```

---

## Custom Exception

```python
class InvalidAgeError(Exception):
    pass
```

---

# Object-Oriented Programming

## Class

```python
class Dog:
    pass
```

---

## Object

```python
dog = Dog()
```

---

## Constructor

```python
class Dog:
    def __init__(self, name):
        self.name = name
```

---

## Instance Method

```python
class Dog:
    def bark(self):
        print("Woof")
```

---

## Class Variable

```python
class Dog:
    species = "Canine"
```

---

## Instance Variable

```python
self.name
```

---

## Inheritance

```python
class Animal:
    def speak(self):
        print("Sound")


class Dog(Animal):
    pass
```

---

## Method Overriding

```python
class Dog(Animal):
    def speak(self):
        print("Woof")
```

---

## super()

```python
super().__init__()
```

---

## Class Method

```python
@classmethod
def create(cls): ...
```

---

## Static Method

```python
@staticmethod
def add(a, b):
    return a + b
```

---

## Property

```python
@property
def full_name(self):
    return self.name
```

---

## Dataclass

```python
from dataclasses import dataclass


@dataclass
class User:
    name: str
    age: int
```

---

# Iterators

Create iterator:

```python
numbers = iter([1, 2, 3])
```

Next:

```python
next(numbers)
```

Iterator protocol:

```python
__iter__()

__next__()
```

---

# Generators

Yield:

```python
def numbers():

    yield 1

    yield 2

    yield 3
```

Loop:

```python
for n in numbers():
    print(n)
```

Generator expression:

```python
squares = (x * x for x in range(5))
```

Benefits:

- Memory efficient
- Lazy evaluation
- Great for large datasets

---

# Decorators

Basic:

```python
def decorator(func):

    def wrapper():

        print("Before")

        func()

        print("After")

    return wrapper
```

Usage:

```python
@decorator
def hello():
    print("Hello")
```

Common decorators:

```python
@property

@classmethod

@staticmethod

@lru_cache
```

---

# Context Managers

Recommended:

```python
with open("file.txt") as file:
    print(file.read())
```

Custom:

```python
class Database:
    def __enter__(self): ...

    def __exit__(self, exc_type, exc, tb): ...
```

Benefits:

- Automatic cleanup
- Close files
- Release resources

---

# Type Hinting

Basic:

```python
name: str

age: int

price: float
```

Functions:

```python
def greet(name: str) -> str:
    return f"Hello {name}"
```

List:

```python
list[int]
```

Dictionary:

```python
dict[str, int]
```

Tuple:

```python
tuple[str, int]
```

Optional:

```python
from typing import Optional

name: Optional[str]
```

Union:

```python
from typing import Union

value: Union[int, str]
```

Any:

```python
from typing import Any
```

Callable:

```python
Callable[[int], str]
```

Type Alias:

```python
UserId = int
```

---

# Async Programming

Coroutine:

```python
async def hello():
    return "Hello"
```

Await:

```python
await hello()
```

Run:

```python
import asyncio

asyncio.run(main())
```

Sleep:

```python
await asyncio.sleep(1)
```

Task:

```python
task = asyncio.create_task(fetch())
```

Gather:

```python
await asyncio.gather(task1, task2)
```

Async Loop:

```python
async for item in generator:
    ...
```

Async Context Manager:

```python
async with session:
    ...
```

---

# Common Built-in Functions

```python
len()

type()

isinstance()

print()

input()

range()

enumerate()

zip()

sorted()

reversed()

min()

max()

sum()

abs()

round()

any()

all()

map()

filter()

open()

dir()

help()

id()

hash()
```

---

# Best Practices

- Prefer `pathlib` over `os.path`.
- Use `with` when working with files.
- Catch specific exceptions instead of `Exception`.
- Use dataclasses for simple data containers.
- Favor generators for large datasets.
- Use type hints throughout new projects.
- Prefer composition over deep inheritance hierarchies.
- Write asynchronous code only for I/O-bound tasks.

---

# Common Mistakes

- Forgetting `self` in instance methods.
- Using `except:` without specifying an exception.
- Opening files without closing them.
- Overusing inheritance.
- Forgetting to `await` async functions.
- Returning values from generators instead of yielding them.
- Ignoring type hints in larger projects.

---

# Interview Tips

Know how to explain:

- Module vs Package
- Class vs Object
- Inheritance vs Composition
- `@staticmethod` vs `@classmethod`
- `@property`
- Iterator vs Generator
- Generator vs List
- Decorator execution
- `with` statement
- Type hints
- `async` vs `threading`
- Why FastAPI uses `async`