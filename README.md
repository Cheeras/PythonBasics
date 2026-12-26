# PythonBasics

A comprehensive collection of Python basics Jupyter Notebooks and reference notes for learning Python programming fundamentals from scratch. Covers syntax, variables, data types, operators, control flow, data structures, functions, and more.

---

## 📂 Project Structure

```
PythonBasics/
├── 00-Notes/                          # 📘 Reference & study notes
│   ├── SlicingNotes.md                # Comprehensive slicing guide: [start:stop:step], negative indexing, patterns & edge cases
│   └── functionsNotes.md              # Functions deep-dive: definition, parameters, *args/**kwargs, return values
│
├── 01-Basics/                         # 🟢 Basic Python concepts
│   ├── 1.0.basic.ipynb                # Syntax & semantics — case sensitivity, indentation, comments, common errors
│   ├── 1.1-Variables.ipynb            # Variables — declaration, naming conventions, type checking, type conversion, dynamic typing, input()
│   ├── 1.2-Datatypes.ipynb            # Data types — int, float, str, bool; advanced types (list, tuple, set, dict); type conversion & errors
│   └── 1.3-Operator.ipynb             # Operators — arithmetic, comparison, logical; simple calculator example
│
├── 02-Control Flow/                   # 🔀 Decision making & iteration
│   ├── conditionalstatements.ipynb    # if, elif, else — voting eligibility, grading system, nested conditions, best practices
│   ├── Loops.ipynb                    # for loops (range, string, list), while loops, break/continue/pass, nested loops
│   └── Assignements.ipynb             # Practice: even/odd checker, factorial, multiplication table, ATM simulation, login system
│
├── 03-Data Structures/                # 📦 Core Python data structures
│   ├── 3.1-Lists.ipynb                # Lists — creation, indexing, slicing, methods (append/insert/remove/pop/sort), list comprehension
│   ├── 3.1.1-ListExamples.ipynb       # Real-world examples — to-do list manager, student grades, inventory, feedback analysis
│   ├── 3.2-Tuples.ipynb               # Tuples — creation, indexing, slicing, immutability, methods, packing/unpacking, nested tuples
│   ├── 3.3-Sets.ipynb                 # Sets — creation, add/remove, membership testing, union/intersection/difference, practical examples
│   ├── 3.4-Dictionaries.ipynb         # Dictionaries — CRUD, keys/values/items, iteration, nested dicts, dict comprehension, merging
│   ├── 4.1-functions.ipynb            # Functions — def, parameters (positional/keyword/default/*args/**kwargs), return values, scope
│   ├── 4.2-examplesfunctions.ipynb   # Function examples — temp conversion, password strength, shopping cart, palindrome, factorial, word frequency, email validation
│   ├── 4.3-Lambda.ipynb              # Lambda functions — anonymous functions, syntax, converting normal functions to lambda, use with map()
│   ├── 4.4-Mapsfunction.ipynb        # map() function — applying functions to iterables, list comprehension, named function, lambda, multiple iterables, built-in functions
│   ├── 4.5-filterfunctions.ipynb     # filter() function — filtering iterables with named functions & lambda, single & multiple conditions, filtering dicts
│   └── sample.txt                    # Sample text file for word frequency counter example
│
├── 04-Recap-Assignments/              # 📝 Recap & practice exercises
│   ├── 1.Assignment.ipynb            # Data structures recap: lists vs tuples, set uniqueness, dicts vs lists, list comprehension, set ops
│   ├── 2-RecapList.ipynb             # List recap: creation, indexing (positive & negative), slicing, len()
│   ├── 3-RecapSet.ipynb              # Set recap: creation ({} vs set()), methods, set comprehension, converting lists to sets
│   ├── 4-RecapSet-Assignment.ipynb   # Set practice (questions only): duplicates, common friends, vowels, attendance, inventory
│   ├── 5-RecapTuples.ipynb           # Tuple recap: creation, indexing, slicing, count/index, immutability, list/tuple conversion
│   ├── 6-Assignment-funtions.ipynb   # Functions assignment: filter with lambda, default parameters, map with lambda, *args, recursion, positional vs keyword args
│   ├── 8-Assignements_FlowChart_Pseudocode.ipynb  # Flowchart & pseudocode assignment: symbols, leap year, problem-solving framework
│   └── flowchart_to_calculate_average_of_three_numbers.jpg  # Flowchart: average of three numbers
│
├── 05-Basics-of-Problem-Solving/     # 🧠 Problem-solving fundamentals
│   ├── BasicsofProblemSolving.ipynb  # Problem-solving steps: analyze, break down, pseudocode, dry-run, edge cases
│   ├── PrcessToSolveAProblem.ipynb   # Process to solve a problem: input/output/constraints, subproblems, examples
│   ├── Pseudocode.py                 # Pseudocode example: adding two numbers
│   ├── FlowChartComponents.jpg       # Flowchart component reference diagram
│   ├── FlowchartAddTwonumbres.png    # Flowchart: adding two numbers
│   └── FindtheMaximum of the2 numbers.png  # Flowchart: maximum of two numbers
│
├── requirement.txt                    # 📦 Python dependencies (ipykernel)
├── README.md                          # ℹ️ This file
└── .gitignore                         # 🙈 Git ignore rules (venv/, __pycache__, .ipynb_checkpoints, .vscode/)
```

---

## 🚀 Getting Started

### Prerequisites
- **Python 3.x** (the notebooks use Python 3.14)
- **Jupyter Notebook** or **VS Code** with the [Python extension](https://marketplace.visualstudio.com/items?itemName=ms-python.python)

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Cheeras/PythonBasics.git
   cd PythonBasics
   ```

2. **(Optional) Create and activate a virtual environment:**
   ```bash
   python -m venv venv
   # On Windows:
   .\venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirement.txt
   ```

4. **Launch the notebooks:**
   ```bash
   jupyter notebook
   ```
   Or open the project folder in VS Code and open any `.ipynb` file.

---

## 📓 Topics Covered

### 01 — Basics

#### 1.0 — Syntax & Semantics
- Python's syntax rules, case sensitivity, and code structure
- Indentation-based block scoping (no curly braces)
- Single-line (`#`) and multi-line (`""" """`) comments
- Understanding semantics — what the code actually does
- Common syntax errors (missing colons, incorrect indentation) and how to fix them

#### 1.1 — Variables
- **Declaration & assignment** — `name = "Shankar"`, `age = 35`
- **Naming conventions** — snake_case, valid vs invalid names (no keywords, no leading digits)
- **Type checking** — `type()` function
- **Type conversion** — `int()`, `str()`, `float()`
- **Dynamic typing** — variables can change type at runtime
- **User input** — `input()` function (always returns a string)
- **Practical example** — Simple calculator taking user input

#### 1.2 — Data Types
| Type | Example | Description |
|------|---------|-------------|
| `int` | `age = 35` | Whole numbers |
| `float` | `height = 5.10` | Decimal numbers |
| `str` | `name = "Shankar"` | Text data |
| `bool` | `is_student = True` | `True` / `False` values |
| `list` | `fruits = ["apple", "banana"]` | Ordered, mutable collection |
| `tuple` | `point = (10, 20)` | Ordered, immutable collection |
| `set` | `unique = {1, 2, 3}` | Unordered, no duplicates |
| `dict` | `student = {"name": "Shankar"}` | Key-value pairs |

- **Type conversion** between data types
- **Common errors** — `TypeError` when mixing incompatible types (e.g., `"Hello" + 5`) and how to fix with `str()`

#### 1.3 — Operators
- **Arithmetic:** `+`, `-`, `*`, `/`, `//` (floor division), `%` (modulus), `**` (exponentiation)
- **Comparison:** `==`, `!=`, `>`, `<`, `>=`, `<=`
- **Logical:** `and`, `or`, `not`
- **Practical example** — Building a simple calculator with user input and conditional logic

---

### 02 — Control Flow

#### Conditional Statements (`if`, `elif`, `else`)
- `if` statement — execute code when a condition is `True`
- `else` — fallback when the `if` condition is `False`
- `elif` — chain multiple conditions
- **Nested conditionals** — conditions inside conditions
- **Practical examples:** voting eligibility checker, student grading system
- **Common errors:** missing colons, incorrect indentation, using `=` instead of `==`

#### Loops (`for`, `while`)
- **`for` loop** — iterating over `range()`, strings, and lists
- **`while` loop** — condition-based looping with a counter or sentinel value
- **Loop control statements:**
  - `break` — exit the entire loop immediately
  - `continue` — skip the rest of the current iteration, move to the next
  - `pass` — do nothing (placeholder)
- **Nested loops** — loops inside loops (e.g., multiplication table)
- **Practice assignments:**
  - Even/odd number checker
  - Factorial calculation using `for` loop
  - Multiplication table using nested loops
  - ATM withdrawal simulation
  - Login system with retry logic

---

### 03 — Data Structures

#### 3.1 — Lists
- **Creating lists** — empty `[]`, with elements, mixed types
- **Indexing** — positive (`fruits[0]`) and negative (`fruits[-1]`)
- **Slicing** — `fruits[1:3]`, `fruits[:3]`, `fruits[::2]`
- **Modifying** — `append()`, `insert()`, `remove()`, `pop()`
- **List methods** — `index()`, `count()`, `sort()`
- **Sorting nuances** — ASCII/Unicode ordering; case-insensitive sort with `key=str.lower`
- **List comprehension** — `[expr for item in iterable]` with optional `if` filtering

#### 3.1.1 — Real-World List Examples
- **To-Do List Manager** — add/remove tasks, membership check with `in`
- **Student Grades** — store scores, calculate average (`sum()/len()`), find min/max
- **Inventory Management** — track stock, availability checks
- **User Feedback Analysis** — collect ratings, count positive responses with generator expression + `sum()`

#### 3.2 — Tuples
- **Creating tuples** — `()`, `tuple()` constructor, packing without parentheses
- **Accessing** — positive & negative indexing, slicing `[start:stop:step]`
- **Operations** — concatenation (`+`), repetition (`*`)
- **Immutability** — tuples cannot be modified after creation (demonstrated `TypeError`)
- **Methods** — `count()` and `index()`
- **Packing & unpacking** — extended unpacking with `*`
- **Nested tuples** — creating and iterating over tuples inside tuples

#### 3.3 — Sets
- **Creating sets** — `{}` (caution: `{}` creates an empty dict) vs `set()`
- **Characteristics** — unordered, mutable, no duplicates
- **Adding & removing** — `add()`, `remove()`, `discard()`, `pop()`, `clear()`
- **Membership testing** — fast lookups with `in`
- **Mathematical operations** — `union()`, `intersection()`, `difference()`, `symmetric_difference()`
- **Set methods** — `issubset()`, `issuperset()`
- **Practical examples** — removing duplicates from a list, counting unique words

#### 3.4 — Dictionaries
- **Creating dicts** — `{}` with key-value pairs, `dict()` constructor
- **Accessing** — square brackets (`student['name']`) vs `get()` (with default fallback)
- **Modifying** — add/update keys, delete with `del`
- **Methods** — `keys()`, `values()`, `items()`, `copy()`
- **Shallow vs deep copy** — reference behavior with `=` vs independent copy with `.copy()`
- **Iterating** — looping through keys, values, and items with `.items()`
- **Nested dicts** — accessing multi-level structures
- **Dict comprehension** — `{x: x**2 for x in range(5)}` with conditional filtering
- **Practical examples** — frequency counting, merging dicts with `**` unpacking

#### 4.1 — Functions
- **Defining functions** — `def` keyword, function naming, docstrings
- **Parameters:**
  - **Positional arguments** — matched by order
  - **Keyword arguments** — matched by name, order-independent
  - **Default parameters** — fallback values when argument is omitted
  - **`*args`** — variable-length positional arguments (collected as a tuple)
  - **`**kwargs`** — variable-length keyword arguments (collected as a dict)
  - **Combining `*args` and `**kwargs`** — must be in order: positional, `*args`, keyword, `**kwargs`
- **Return values** — single value, multiple values (as a tuple with unpacking), implicit `None`
- **Scope** — local vs global variables, the `global` keyword
- **Lambda functions** — anonymous one-liner functions with `lambda`
- **Quick reference:**

### 4.2 — Function Examples

Practical real-world examples demonstrating functions in action:

| Example | Description |
|---------|-------------|
| **Temperature Conversion** | Convert between Celsius and Fahrenheit (`'C'` or `'F'` unit flag) |
| **Password Strength Checker** | Validate password length (≥8), digits, lowercase, uppercase, and special characters |
| **Shopping Cart Total** | Calculate total cost by iterating over cart items (price × quantity) |
| **Palindrome Checker** | Check if a string reads the same forward and backward (case-insensitive, ignores spaces) |
| **Factorial (Recursion)** | Calculate `n!` using a recursive function — base case `n==0` returns `1` |
| **Word Frequency Counter** | Read a file, split into words, clean punctuation, and count occurrences with a dictionary |
| **Email Validator** | Validate email format using `re.match()` with a regex pattern (`username@domain.tld`)

### 4.3 — Lambda Functions

**Lambda functions** are small anonymous functions defined using the `lambda` keyword. They can have any number of arguments but only one expression.

```python
# Syntax: lambda arguments: expression
add = lambda a, b: a + b
print(add(20, 30))  # 50
```

**Key topics covered:**
- **Syntax** — `lambda arguments: expression`
- **Converting normal functions to lambda** — `def even(num): return num%2==0` → `lambda num: num%2==0`
- **Using lambda with `map()`** — `list(map(lambda x: x**2, numbers))`

### 4.4 — The `map()` Function

The `map()` function applies a given function to all items in an iterable and returns a map object (iterator). It takes two arguments: a function and an iterable.

**Ways to square each element (no lambda):**
- **List comprehension** — `[n**2 for n in numbers]`
- **Named function + `map()`** — `list(map(square, numbers))`
- **`for` loop with `append()`** — iterate, square, and append to a new list
- **`for` loop with inline modification** — modify elements in place by index

**Other `map()` examples covered:**
- **Lambda with `map()`** — `list(map(lambda x: x**2, numbers))`
- **Multiple iterables** — `list(map(lambda x, y: x + y, numbers1, numbers2))`
- **Built-in functions** — `list(map(int, str_numbers))`, `list(map(str.upper, fruits))`
- **Named function with dicts** — extracting a key from a list of dictionaries

| Concept | Syntax | Description |
|---------|--------|-------------|
| Basic function | `def func():` | No parameters, no return |
| With parameters | `def func(a, b):` | Accepts two arguments |
| Default parameter | `def func(a=10):` | Defaults to 10 if omitted |
| `*args` | `def func(*args):` | Any number of positional args → tuple |
| `**kwargs` | `def func(**kwargs):` | Any number of keyword args → dict |
| Return value | `return value` | Sends value back to caller |
| Multiple returns | `return a, b` | Returns a tuple `(a, b)` |

---

### 4.5 — The `filter()` Function

The `filter()` function constructs an iterator from elements of an iterable for which a function returns `True`. It is used to filter out items from a list (or any other iterable) based on a condition.

**Examples covered:**
- **Named function with `filter()`** — `list(filter(even, lst))` — filter even numbers from a list
- **Lambda with `filter()`** — `list(filter(lambda x: x > 5, numbers))` — filter numbers greater than 5
- **Multiple conditions** — `list(filter(lambda x: x > 5 and x % 2 == 0, numbers))` — numbers > 5 AND even
- **Filtering dictionaries** — `filter(age_greater_than_25, people)` — filter people older than 25 from a list of dicts

---

### 05 — Basics of Problem Solving

#### Process to Solve a Problem
- **Analyze the problem** — identify inputs, outputs, and constraints
- **Break down** — decompose the problem into smaller subproblems
- **Enlist concepts** — recall relevant programming concepts needed
- **Work through examples** — take 2–3 examples to clarify understanding
- **Write pseudocode** — outline the solution on paper first
- **Dry run** — manually trace through your examples using the pseudocode
- **Write the solution** — translate pseudocode into actual code
- **Check edge cases** — test boundary conditions and corner cases

> **Note:** Think twice and write once — this analysis reduces errors during coding.

#### Pseudocode Example
A pseudocode example for adding two numbers (see [`Pseudocode.py`](05-Basics-of-Problem-Solving/Pseudocode.py)):
```
Begin
    Input FirstNumber
    Input SecondNumber
    SUM = FirstNumber + SecondNumber
    print SUM
End
```

#### Flowcharts
- **Flowchart Components** — reference diagram of standard flowchart symbols (start/end, process, decision, input/output, arrows)
- **Adding Two Numbers** — flowchart illustrating the addition algorithm
- **Maximum of Two Numbers** — flowchart for finding the larger of two numbers

---

### 04 — Recap & Practice Assignments

#### 1 — Data Structures Recap Assignment
- **Lists vs Tuples** — comparing mutability, performance, and use cases
- **Unique Elements with Sets** — removing duplicates from a list using `set()`
- **Dicts vs Lists** — when to use each data structure
- **List Comprehension** — concise list creation with filtering
- **Set Operations** — union, intersection, and difference

#### 2 — Recap List
- Review of list creation, positive/negative indexing, slicing, and `len()`
- Hands-on exercises reinforcing core list operations

#### 3 — Recap Set
- Creating sets (`{}` vs `set()` — empty set caveat)
- Methods: `add()`, `update()`, `pop()`
- Set operations: `|` (union), `&` (intersection), `-` (difference), `^` (symmetric difference)
- Converting lists to sets to remove duplicates
- Set comprehension: `{word[0] for word in words}`

#### 4 — Recap Set Assignment (Questions Only)
| Exercise | Description |
|----------|-------------|
| **Remove Duplicates** | Use a set to deduplicate a list |
| **Common Friends** | Intersection, difference & union of two friend sets |
| **Vowel Finder** | Set comprehension from a sentence + membership testing |
| **Student Attendance** | Disjoint check, add/remove names, count elements |
| **Product Inventory Check** | Difference, intersection & membership test on shop vs wanted items |

#### 5 — Recap Tuples
- Creating tuples: `()`, `tuple()` constructor, packing without parentheses
- Accessing elements: positive & negative indexing
- Slicing: `[start:stop:step]`
- Methods: `count()` and `index()`
- Immutability confirmation (TypeError on modification attempt)
- Type conversion: `list()` ↔ `tuple()`

#### 6 — Functions Assignment
Practice questions covering:
- **filter() with lambda** — filter even numbers from a list using `filter` and a lambda
- **Default parameters** — `greet()` function with a default greeting message ("Hello")
- **map() with lambda** — product of corresponding elements in two lists using `map` and a lambda
- **Positional vs keyword arguments** — explanation with clear examples
- **Recursive factorial** — recursive function to calculate factorial of a non-negative integer
- **`*args`** — function that takes variable-length positional arguments and returns their sum

---

### 00 — Reference Notes

#### Slicing Notes ([`SlicingNotes.md`](00-Notes/SlicingNotes.md))
A comprehensive Markdown reference covering every aspect of Python slicing:
- **Basic Syntax** — `[start:stop]` (inclusive start, exclusive stop)
- **Extended Syntax** — `[start:stop:step]`
- **`:` vs `::`** — what each controls and when to use them
- **Negative Indexing** — counting from the end with `-1`, `-2`, etc.
- **Negative Step** — reversing sequences with `[::-1]`
- **Omitting values** — defaults for start, stop, and step
- **Slicing different types** — lists, tuples, and strings
- **Common patterns** — reversing, every-nth element, palindrome check, shallow copy
- **Edge cases** — empty slices, out-of-range indices, step of zero (`ValueError`), slice assignment
- **Practice exercises** — 10 hands-on questions with answers

#### Functions Notes ([`functionsNotes.md`](00-Notes/functionsNotes.md))
A detailed companion to the functions notebook:
- **Introduction to Functions** — why functions matter (reusability, organization, readability)
- **Defining Functions** — `def` keyword, docstrings, syntax
- **Calling Functions** — invocation with parentheses
- **Function Parameters** — positional vs keyword arguments
- **Default Parameters** — fallback values with examples
- **Variable-Length Arguments** — `*args` (tuple of positional args), `**kwargs` (dict of keyword args), combining both
- **Return Statement** — single value, multiple values (tuple unpacking), implicit `None`
- **Quick Reference Table** — syntax summary for each concept
- **Common Mistakes** — forgetting parentheses, mutable defaults, argument ordering errors

---

## 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| **VS Code** | Primary code editor with Python extension |
| **Jupyter Notebook** (`.ipynb`) | Interactive learning environment with executable code cells |
| **Python 3.14** | Runtime (ipykernel kernel for notebooks) |
| **Git** | Version control |

## 📦 Dependencies

The project has a single dependency (see [`requirement.txt`](requirement.txt)):

- `ipykernel` — Jupyter kernel for Python, required to run `.ipynb` notebooks

## 🙈 .gitignore

The following are excluded from version control:

- `venv/`, `myvenv/` — virtual environments
- `__pycache__/`, `*.pyc`, `*.pyo`, `*.pyd` — Python bytecode cache
- `.ipynb_checkpoints/` — Jupyter auto-save checkpoints
- `.vscode/` — local VS Code settings
- `.DS_Store`, `Thumbs.db` — OS-specific files

---

## 🤝 Contributing

This project is for educational purposes. Feel free to fork, open issues, or submit pull requests with improvements, corrections, or additional learning materials.

## 📝 License

This project is for educational purposes. Use it freely to learn and teach Python.