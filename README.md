# PythonBasics

A collection of Python basics notebooks and scripts for learning Python programming fundamentals.

## 📂 Project Structure

```
PythonBasics/
├── 00-Notes/               # Reference notes
│   └── SlicingNotes.md     # Detailed reference notes on Python slicing — [start:stop:step], negative indexing, patterns & edge cases
├── 01-Basics/              # Basic Python concepts
│   ├── 1.0.basic.ipynb     # Syntax & semantics
│   ├── 1.1-Variables.ipynb # Variables, naming, type checking & conversion
│   ├── 1.2-Datatypes.ipynb # Data types
│   └── 1.3-Operator.ipynb  # Operators
├── 02-Control Flow/        # Control flow concepts
│   ├── conditionalstatements.ipynb  # if, elif, else statements
│   ├── Loops.ipynb         # for loops, while loops, loop control
│   └── Assignements.ipynb  # Practice assignments on control flow
├── 03-Data Structures/     # Python data structures
│   ├── 3.1-Lists.ipynb     # Lists — creation, indexing, slicing, methods & list comprehension
│   ├── 3.1.1-ListExamples.ipynb  # Real-world list examples — to-do list, grades, inventory & feedback
│   ├── 3.2-Tuples.ipynb    # Tuples — creation, access, operations, immutability, methods, packing/unpacking & nested tuples
│   ├── 3.3-Sets.ipynb      # Sets — creation, operations, methods & practical examples
│   ├── 3.4-Dictionaries.ipynb  # Dictionaries — creation, access, modification, methods, iteration, nested dicts & comprehensions
│   └── 4.1-functions.ipynb # Functions in Python — definition, parameters, return values & scope
├── 04-Recap-Assignments/   # Recap & practice assignments
│   ├── 4.1.Assignment.ipynb    # Assignment covering lists vs tuples, unique elements with sets, dicts vs lists, list comprehension & set operations
│   ├── 5.1-RecapList.ipynb     # Recap of list operations — indexing, slicing, negative indexing & len()
│   ├── 6.1-RecapSet.ipynb      # Recap of set operations — creation, methods, membership testing & set operations
│   ├── 6.2-RecapSet-Assignment.ipynb  # Beginner-level set practice questions — duplicates, common items, vowels, attendance & inventory
│   └── 6.3-RecapTuples.ipynb     # Recap of tuple operations — creation, indexing, slicing, methods, immutability & type conversion
├── requirement.txt          # Python dependencies
├── README.md               # This file
└── .gitignore              # Git ignore rules
```

## 🚀 Getting Started

### Prerequisites
- Python 3.x
- Jupyter Notebook / VS Code with Python extension

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/Cheeras/PythonBasics.git
   cd PythonBasics
   ```

2. (Optional) Create and activate a virtual environment:
   ```bash
   python -m venv venv
   # On Windows:
   .\venv\Scripts\activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirement.txt
   ```

## 📓 Topics Covered

### 1.0 — Syntax & Semantics
- Python's syntax rules, case sensitivity, indentation, and code structure
- Single-line and multi-line comments
- Common syntax errors and how to avoid them

### 1.1 — Variables
- Declaring and assigning variables
- Naming conventions and valid/invalid names
- Variable types and type checking (`type()`)
- Type conversion (`int()`, `str()`, `float()`)
- Dynamic typing in Python
- Taking user input with `input()`
- Simple calculator example

### 1.2 — Data Types
- **Integers** (`int`) — Whole numbers (e.g., `age = 35`)
- **Floating-point numbers** (`float`) — Decimal numbers (e.g., `height = 5.10`)
- **Strings** (`str`) — Text data (e.g., `name = "Shankar"`)
- **Booleans** (`bool`) — `True` / `False` values
- **Advanced Data Types** — Lists, Tuples, Sets, Dictionaries
- Type conversion between data types
- **Common Errors** — TypeError when mixing types (e.g., `"Hello" + 5`) and how to fix with `str()`

### 1.3 — Operators
- **Arithmetic Operators** — Addition (`+`), Subtraction (`-`), Multiplication (`*`), Division (`/`), Floor Division (`//`), Modulus (`%`), Exponentiation (`**`)
- **Comparison Operators** — Equal to (`==`), Not Equal to (`!=`), Greater than (`>`), Less than (`<`), Greater than or equal to (`>=`), Less than or equal to (`<=`)
- **Logical Operators** — `and`, `or`, `not`
- **Practical Examples** — Simple calculator program using user input

## 02-Control Flow

### Conditional Statements (if, elif, else)
- `if` statement — Executing code based on a condition
- `else` statement — Handling the false case
- `elif` statement — Multiple condition checks
- Nested conditional statements
- Practical examples and common errors

### Loops
- **`for` loop** — Iterating over a range, string, and list
- **`while` loop** — Condition-based looping
- **Loop control statements** — `break`, `continue`, `pass`
- **Nested loops**
- **Practical Examples and Common Errors**
- **Assignments** — Practice exercises covering both conditional statements and loops (even/odd check, ATM withdrawal simulation, login system, sum-based for loop exercises)

## 03-Data Structures

### 3.1 — Lists
- **Creating Lists** — Empty lists, lists with elements, and mixed-type lists
- **Accessing Elements** — Positive indexing (`fruits[0]`) and negative indexing (`fruits[-1]`)
- **Slicing Lists** — Extracting sublists with `fruits[1:]`, `fruits[1:3]`
- **Modifying Lists** — `append()`, `insert()`, `remove()`, `pop()`
- **List Methods** — `index()`, `count()`, `sort()`
- **Case Sensitivity in Sorting** — Understanding ASCII/Unicode ordering and case-insensitive sorting with `key=str.lower`
- **List Comprehension** — Concise syntax for creating lists with `[expr for item in iterable]`, including conditional filtering and function calls

### 3.1.1 — Real-World List Examples
- **To-Do List Manager** — Creating, adding, removing tasks, and checking membership with `in`
- **Student Grades** — Storing grades, calculating average with `sum()/len()`, finding min/max
- **Inventory Management** — Tracking stock items, adding/removing items, stock availability checks
- **User Feedback Analysis** — Collecting feedback, counting positive responses with a generator expression and `sum()`

### 3.2 — Tuples
- **Creating Tuples** — Using parentheses `()`, the `tuple()` constructor, and packing without parentheses
- **Accessing Elements** — Positive and negative indexing, slicing (`[start:stop:step]`)
- **Tuple Operations** — Concatenation (`+`) and repetition (`*`)
- **Immutable Nature** — Tuples cannot be modified after creation (demonstrated with a `TypeError`)
- **Tuple Methods** — `count()` and `index()`
- **Packing and Unpacking** — Packing values into a tuple, unpacking into variables, and using `*` for extended unpacking
- **Nested Tuples** — Creating and accessing tuples inside tuples, iterating over nested tuples

### 3.3 — Sets
- **Creating Sets** — Using curly braces `{}` and the `set()` constructor
- **Set Characteristics** — Unordered, mutable, no duplicate elements
- **Adding & Removing Elements** — `add()`, `remove()`, `discard()`, `pop()`, `clear()`
- **Membership Testing** — Using `in` operator for fast lookups
- **Mathematical Set Operations** — `union()`, `intersection()`, `difference()`, `symmetric_difference()`
- **Set Methods** — `issubset()`, `issuperset()`, `intersection_update()`
- **Practical Examples** — Removing duplicates from a list, counting unique words in text

### 3.4 — Dictionaries
- **Creating Dictionaries** — Using curly braces `{}` and the `dict()` constructor
- **Accessing Elements** — Using square brackets `student['name']` and the `get()` method with default values
- **Modifying Dictionaries** — Adding, updating, and deleting key-value pairs (`del`)
- **Dictionary Methods** — `keys()`, `values()`, `items()`, `copy()`
- **Shallow vs Deep Copy** — Understanding reference vs independent copies with `=` and `.copy()`
- **Iterating Over Dictionaries** — Looping through keys, values, and key-value pairs with `.items()`
- **Nested Dictionaries** — Creating and accessing dictionaries inside dictionaries
- **Dictionary Comprehension** — Concise syntax `{x: x**2 for x in range(5)}` with conditional filtering
- **Practical Examples** — Frequency counting with dictionaries, merging two dictionaries using `**` unpacking

### 4.1 — Functions
- **Defining Functions** — Using the `def` keyword, function naming, and docstrings
- **Function Parameters** — Positional arguments, keyword arguments, default parameters, `*args` and `**kwargs`
- **Return Values** — Returning single and multiple values, `return` vs `print()`
- **Scope** — Local vs global variables, the `global` keyword
- **Lambda Functions** — Anonymous functions with `lambda`
- **Practical Examples** — Calculator functions, validation helpers, reusable logic

## 04-Recap-Assignments

### 4.1 — Recap Assignment
- **Lists vs Tuples** — Comparing list and tuple behavior
- **Unique Elements with Sets** — Removing duplicates
- **Dicts vs Lists** — Choosing the right data structure
- **List Comprehension** — Concise list creation
- **Set Operations** — Union, intersection, and difference

### 5.1 — Recap List
- **List Recap** — Review of list creation, indexing, slicing, negative indexing, and `len()` function
- **Practical Examples** — Revisiting core list operations with hands-on exercises

### 6.1 — Recap Set
- **Creating Sets** — Using curly braces `{}` vs `set()` constructor (empty set caveat)
- **Set Characteristics** — Unordered, mutable, no duplicates
- **Adding & Removing Elements** — `add()`, `update()`, `pop()`
- **Mathematical Set Operations** — Union (`|`), Intersection (`&`), Difference (`-`), Symmetric Difference (`^`)
- **Converting List to Set** — Removing duplicates with `set()`
- **Set Comprehension** — Concise syntax `{word[0] for word in words}`

### 6.2 — Recap Set Assignment
Beginner-level practice questions (questions only, no solutions):
- **Remove Duplicates** — Using a set to deduplicate a list
- **Common Friends** — Intersection, difference & union of two friend sets
- **Vowel Finder** — Set comprehension from a sentence plus membership testing
- **Student Attendance** — Disjoint check, adding/removing names, counting elements
- **Product Inventory Check** — Difference, intersection & membership test on shop vs. wanted items

### 6.3 — Recap Tuples
- **Creating Tuples** — Using parentheses `()`, `tuple()` constructor, and packing without parentheses
- **Accessing Elements** — Positive and negative indexing
- **Slicing Tuples** — Using `[start:stop:step]` syntax
- **Tuple Methods** — `count()` and `index()`
- **Immutability** — Confirming that tuples cannot be modified after creation (TypeError demonstration)
- **Type Conversion** — Converting between lists and tuples using `list()` and `tuple()`

## 00-Notes

### Slicing Notes (`SlicingNotes.md`)
A comprehensive Markdown reference covering all aspects of Python slicing:
- **Basic Syntax** — `[start:stop]` and **Extended Syntax** — `[start:stop:step]`
- **`:` vs `::`** — What each controls and when to use them
- **Negative Indexing & Negative Step** — Counting from the end and reversing sequences
- **Slicing Different Types** — Lists, tuples, and strings
- **Common Patterns** — Reversing, every-nth element, palindrome check, shallow copy
- **Edge Cases** — Empty slices, out-of-range indices, step of zero, slice assignment
- **Practice Exercises** — 10 hands-on questions with answers

## 🛠️ Tools Used

- **VS Code** with Python extension and Jupyter Notebook support
- **Jupyter Notebook** (.ipynb) for interactive learning

## 📝 License

This project is for educational purposes.