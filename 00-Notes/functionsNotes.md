# Functions in Python

> **Reference:** [4.1-functions.ipynb](/03-Data%20Structures/4.1-functions.ipynb)

## 📋 Agenda

1. Introduction to Functions
2. Defining Functions
3. Calling Functions
4. Function Parameters
5. Default Parameters
6. Variable-Length Arguments (`*args`, `**kwargs`)
7. Return Statement

---

## 1. Introduction to Functions

A **function** is a reusable block of code that performs a specific task. Functions help in:

- **Organizing code** — Breaking a program into logical, manageable pieces
- **Reusing code** — Write once, use many times
- **Improving readability** — Well-named functions make code self-documenting

### Why Functions?

Without functions, repeating logic requires copying and pasting the same code, which is **redundant and error-prone**.

```python
# Without a function — repetitive code
num = 24
if num % 2 == 0:
    print("the number is even")
else:
    print("the number is odd")
```

With a function, the logic is defined once and reused anywhere:

```python
# With a function — reusable
def even_or_odd(num):
    """This function finds even or odd"""
    if num % 2 == 0:
        print("The number is even")
    else:
        print("The number is odd")

even_or_odd(28)  # The number is even
even_or_odd(19)  # The number is odd
```

---

## 2. Defining Functions

### Syntax

```python
def function_name(parameters):
    """Docstring"""  # Optional documentation
    # Function body
    return expression  # Optional
```

- **`def`** keyword starts the function definition
- **`function_name`** follows Python naming conventions (snake_case)
- **`parameters`** are optional inputs the function receives
- **Docstring** (`""" """`) describes what the function does
- **`return`** sends a value back to the caller (optional)

### Example

```python
def add(a, b):
    return a + b

result = add(2, 4)  # 2, 4 are arguments passed to parameters a, b
print(result)       # 6
```

> **Parameter vs Argument:** Parameters are the variables listed in the function definition (`a`, `b`). Arguments are the actual values passed when calling the function (`2`, `4`).

---

## 3. Calling Functions

A function must be **called** (invoked) to execute its code. To call a function, use its name followed by parentheses containing the required arguments.

```python
# Definition
def greet(name):
    print(f"Hello {name}")

# Call
greet("Shankar")  # Hello Shankar
```

---

## 4. Function Parameters

Functions can accept parameters to work with different inputs.

### Positional Arguments

Arguments are assigned to parameters in the order they are passed.

```python
def print_numbers(num1, num2, num3, num4):
    print(f"Numbers are {num1} {num2} {num3} {num4}")

print_numbers(10, 20, 30, 40)  # Numbers are 10 20 30 40
```

### Keyword Arguments

Arguments are explicitly assigned to parameters by name, regardless of order.

```python
def print_numbers(num1, num2, num3, num4):
    print(f"Numbers are {num1} {num2} {num3} {num4}")

print_numbers(num4=40, num1=10, num3=30, num2=20)  # Same output
```

---

## 5. Default Parameters

Parameters can have **default values**. If the caller omits that argument, the default is used.

```python
def greet(name="Cheerala"):
    """If no name is provided, 'Cheerala' is used as default"""
    print(f"Hello {name} Welcome to the paradise")

greet("Shankar")  # Hello Shankar Welcome to the paradise
greet()           # Hello Cheerala Welcome to the paradise (uses default)
```

> **Important:** Default parameters must come after non-default parameters in the function signature.

---

## 6. Variable-Length Arguments

When you don't know how many arguments will be passed, use `*args` and `**kwargs`.

### `*args` — Positional Variable-Length Arguments

The `*args` parameter collects any number of **positional** arguments into a **tuple**.

```python
def print_numbers(*nums):
    for number in nums:
        print(number)

print_numbers(20, 30, 40, 50, 60, 70, "shankar")
# Output:
# 20
# 30
# 40
# 50
# 60
# 70
# shankar
```

### `**kwargs` — Keyword Variable-Length Arguments

The `**kwargs` parameter collects any number of **keyword** arguments into a **dictionary**.

```python
def print_details(**kwargs):
    for key, value in kwargs.items():
        print(f"{key}:{value}")

print_details(name="Shankar", age=36, country="India")
# Output:
# name:Shankar
# age:36
# country:India
```

### Combining `*args` and `**kwargs`

You can use both in the same function — `*args` collects positional arguments, `**kwargs` collects keyword arguments.

```python
def print_details(*args, **kwargs):
    for val in args:
        print(f"Positional argument : {val}")
    for key, value in kwargs.items():
        print(f"Keyword arguments {key}:{value}")

print_details(1, 2, 3, 4, "Shankar", name="Shankar", age=36, country="India")
# Output:
# Positional argument : 1
# Positional argument : 2
# Positional argument : 3
# Positional argument : 4
# Positional argument : Shankar
# Keyword arguments name:Shankar
# Keyword arguments age:36
# Keyword arguments country:India
```

> **Order matters:** `*args` must come before `**kwargs` in the function signature.

---

## 7. Return Statement

The `return` statement sends a value back to the caller. A function can return:

### Single Value

```python
def multiply(a, b):
    return a * b

result = multiply(4, 8)
print(result)  # 32
```

### Multiple Values (as a tuple)

```python
def multiply(a, b):
    return a * b, a

result = multiply(4, 8)
print(result)  # (32, 4)

# Unpacking the returned tuple
product, first_num = multiply(4, 8)
print(product)    # 32
print(first_num)  # 4
```

### No Return (returns `None`)

If a function has no `return` statement, it implicitly returns `None`.

```python
def say_hello(name):
    print(f"Hello {name}")

result = say_hello("Shankar")  # Hello Shankar
print(result)                  # None
```

---

## 🔍 Quick Reference

| Concept | Syntax | Description |
|---------|--------|-------------|
| Basic function | `def func():` | Define a function with no parameters |
| With parameters | `def func(a, b):` | Function that accepts two parameters |
| Default parameter | `def func(a=10):` | Parameter defaults to 10 if not provided |
| `*args` | `def func(*args):` | Accept any number of positional arguments (tuple) |
| `**kwargs` | `def func(**kwargs):` | Accept any number of keyword arguments (dict) |
| Return value | `return value` | Send a value back to the caller |
| Multiple returns | `return a, b` | Returns a tuple `(a, b)` |

---

## ⚠️ Common Mistakes

| Mistake | Explanation |
|---------|-------------|
| Forgetting parentheses when calling | `func` vs `func()` — without `()`, you reference the function object, not call it |
| Mutable default parameters | `def func(lst=[])` — the list is shared across calls; use `None` instead |
| Mixing positional and keyword args order | Positional args must come before keyword args in a call |
| Using `*args` after `**kwargs` | `*args` must come before `**kwargs` in the definition |