# Python Cheat Sheet

> A practical Python reference for AI Platform Engineers, Forward Deployed Engineers (FDEs), Backend Engineers, DevOps Engineers, and Cloud Engineers.

---

# Table of Contents

1. Python Fundamentals
2. Variables
3. Data Types
4. Operators
5. Strings
6. Lists
7. Tuples
8. Sets
9. Dictionaries
10. Control Flow
11. Loops
12. Functions
13. Scope (LEGB)
14. Comprehensions

---

# Python Fundamentals

## Zen of Python

```python
import this
```

Key principles:

- Beautiful is better than ugly.
- Explicit is better than implicit.
- Simple is better than complex.
- Readability counts.

---

## Running Python

```bash
python main.py
```

Using uv:

```bash
uv run python main.py
```

Interactive shell:

```bash
python
```

---

## Comments

```python
# Single-line comment
```

```python
"""
Multi-line string / docstring
"""
```

---

## Printing

```python
print("Hello World")
```

Multiple values:

```python
name = "Adam"
age = 46

print(name, age)
```

Separator:

```python
print("A", "B", sep="-")
```

Output:

```
A-B
```

End character:

```python
print("Hello", end="")
print("World")
```

Output:

```
HelloWorld
```

---

# Variables

Assignment:

```python
name = "Adam"

age = 46

is_admin = True
```

Multiple assignment:

```python
x, y, z = 1, 2, 3
```

Swap values:

```python
a, b = b, a
```

Constants (convention):

```python
PI = 3.14159
```

Delete variable:

```python
del name
```

---

# Data Types

| Type | Example |
|------|---------|
| int | 10 |
| float | 3.14 |
| complex | 2+3j |
| bool | True |
| str | "Hello" |
| list | [1,2,3] |
| tuple | (1,2,3) |
| set | {1,2,3} |
| dict | {"a":1} |
| NoneType | None |

Check type:

```python
type(x)
```

Check instance:

```python
isinstance(x, int)
```

---

# Type Conversion

```python
int("10")

float("3.14")

str(100)

list("abc")

tuple([1, 2, 3])

set([1, 2, 3])

dict()
```

---

# Operators

## Arithmetic

```python
+

-

*

/

//

%

**

```

Example:

```python
10 // 3
```

Output:

```
3
```

---

## Comparison

```python
==

!=

>

<

>=

<=
```

---

## Logical

```python
and

or

not
```

---

## Membership

```python
in

not in
```

---

## Identity

```python
is

is not
```

---

## Assignment

```python
+=

-=

*=

/=

%=

**=
```

---

# Strings

Create:

```python
name = "Adam"
```

Triple quotes:

```python
text = """
Hello
World
"""
```

Length:

```python
len(name)
```

Indexing:

```python
name[0]
```

Negative index:

```python
name[-1]
```

Slicing:

```python
name[0:4]

name[:4]

name[2:]

name[::-1]
```

Concatenation:

```python
first + last
```

Repetition:

```python
"*" * 20
```

---

## f-Strings

```python
name = "Adam"

print(f"Hello {name}")
```

Formatting:

```python
price = 10.5

print(f"${price:.2f}")
```

---

## Useful String Methods

```python
lower()

upper()

title()

capitalize()

strip()

lstrip()

rstrip()

replace()

split()

join()

startswith()

endswith()

find()

count()

isalpha()

isdigit()

isalnum()
```

Example:

```python
text = " hello "

text.strip().title()
```

---

# Lists

Create:

```python
numbers = [1, 2, 3]
```

Mixed types:

```python
items = [1, "abc", True]
```

Access:

```python
numbers[0]
```

Slice:

```python
numbers[1:3]
```

Append:

```python
numbers.append(4)
```

Insert:

```python
numbers.insert(1, 100)
```

Extend:

```python
numbers.extend([5, 6])
```

Remove:

```python
numbers.remove(3)
```

Pop:

```python
numbers.pop()
```

Sort:

```python
numbers.sort()
```

Reverse:

```python
numbers.reverse()
```

Copy:

```python
numbers.copy()
```

Clear:

```python
numbers.clear()
```

Length:

```python
len(numbers)
```

Membership:

```python
2 in numbers
```

---

## List Methods

```text
append()

extend()

insert()

remove()

pop()

clear()

copy()

sort()

reverse()

index()

count()
```

---

## Complexity

| Operation | Complexity |
|------------|------------|
| Index | O(1) |
| Append | O(1) amortized |
| Pop end | O(1) |
| Insert beginning | O(n) |
| Search | O(n) |

---

# Tuples

Create:

```python
point = (10, 20)
```

Single value:

```python
x = (1,)
```

Unpacking:

```python
x, y = point
```

Methods:

```python
count()

index()
```

Immutable.

---

# Sets

Create:

```python
numbers = {1, 2, 3}
```

Empty:

```python
numbers = set()
```

Add:

```python
numbers.add(4)
```

Remove:

```python
numbers.remove(2)
```

Discard:

```python
numbers.discard(5)
```

Union:

```python
a | b
```

Intersection:

```python
a & b
```

Difference:

```python
a - b
```

Symmetric Difference:

```python
a ^ b
```

---

# Dictionaries

Create:

```python
user = {"name": "Adam", "age": 46}
```

Access:

```python
user["name"]

user.get("name")
```

Add:

```python
user["city"] = "Nashville"
```

Update:

```python
user.update({"age": 47})
```

Delete:

```python
del user["age"]
```

Pop:

```python
user.pop("age")
```

Keys:

```python
user.keys()
```

Values:

```python
user.values()
```

Items:

```python
user.items()
```

---

## Dictionary Methods

```text
get()

keys()

values()

items()

update()

pop()

popitem()

clear()

copy()

setdefault()
```

---

# Control Flow

## if

```python
if age >= 18:
    print("Adult")
```

---

## if-else

```python
if age >= 18:
    print("Adult")
else:
    print("Minor")
```

---

## if-elif-else

```python
if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
else:
    grade = "C"
```

---

## match (Python 3.10+)

```python
match status:
    case 200:
        print("OK")
    case 404:
        print("Not Found")
    case _:
        print("Unknown")
```

---

# Loops

## for

```python
for i in range(5):
    print(i)
```

---

## while

```python
while x < 10:
    x += 1
```

---

## enumerate

```python
for index, value in enumerate(items):
    print(index, value)
```

---

## zip

```python
for a, b in zip(names, ages):
    print(a, b)
```

---

## break

```python
break
```

---

## continue

```python
continue
```

---

## pass

```python
pass
```

---

# Functions

Define:

```python
def greet():
    print("Hello")
```

Parameters:

```python
def greet(name):
    return f"Hello {name}"
```

Default:

```python
def greet(name="Guest"): ...
```

Keyword arguments:

```python
greet(name="Adam")
```

Variable arguments:

```python
def func(*args): ...
```

Keyword variable arguments:

```python
def func(**kwargs): ...
```

Lambda:

```python
square = lambda x: x * x
```

---

# Scope (LEGB)

Python searches variables in this order:

```
Local

↓

Enclosing

↓

Global

↓

Built-in
```

---

# Comprehensions

List:

```python
squares = [x * x for x in range(5)]
```

With condition:

```python
evens = [x for x in range(10) if x % 2 == 0]
```

Dictionary:

```python
squares = {x: x * x for x in range(5)}
```

Set:

```python
numbers = {x * x for x in range(5)}
```

Generator:

```python
numbers = (x * x for x in range(5))
```

---

# Best Practices

- Use meaningful variable names.
- Prefer f-strings over string concatenation.
- Use `enumerate()` instead of manual indexing.
- Use `.get()` when accessing optional dictionary keys.
- Prefer comprehensions for simple transformations.
- Keep functions focused on a single responsibility.
- Follow PEP 8 naming conventions.
- Use type hints in new code.

---

# Common Mistakes

- Using mutable objects as default function arguments.
- Comparing with `is` instead of `==`.
- Forgetting that strings and tuples are immutable.
- Modifying a list while iterating over it.
- Accessing missing dictionary keys without `.get()`.
- Shadowing built-in names like `list`, `dict`, or `str`.

---

# Interview Tips

Know how to explain:

- Difference between `==` and `is`
- List vs Tuple
- List vs Set
- Dictionary vs List
- Mutable vs Immutable objects
- `*args` vs `**kwargs`
- LEGB scope
- List comprehensions
- Time complexity of list and dictionary operations