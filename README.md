# PythonBasics

A collection of Python basics notebooks and scripts for learning Python programming fundamentals.

## 📂 Project Structure

```
PythonBasics/
├── 01-Basics/              # Basic Python concepts
│   ├── 1.0.basic.ipynb     # Syntax & semantics
│   ├── 1.1-Variables.ipynb # Variables, naming, type checking & conversion
│   ├── 1.2-Datatypes.ipynb # Data types
│   └── 1.3-Operator.ipynb  # Operators
├── 02-Control Flow/        # Control flow concepts
│   ├── conditionalstatements.ipynb  # if, elif, else statements
│   └── Loops.ipynb         # for loops, while loops, loop control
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
- **Assignments** — 5 sum-based for loop exercises (sum of N numbers, sum of evens, sum of odds, sum of digits, sum of list elements)

## 03-Data Structures

### 3.1 — Lists
- **Creating Lists** — Empty lists, lists with elements, and mixed-type lists
- **Accessing Elements** — Positive indexing (`fruits[0]`) and negative indexing (`fruits[-1]`)
- **Slicing Lists** — Extracting sublists with `fruits[1:]`, `fruits[1:3]`
- **Modifying Lists** — `append()`, `insert()`, `remove()`, `pop()`
- **List Methods** — `index()`, `count()`, `sort()`
- **Case Sensitivity in Sorting** — Understanding ASCII/Unicode ordering and case-insensitive sorting with `key=str.lower`

### 3.2 — Tuples *(coming soon)*
### 3.3 — Sets *(coming soon)*
### 3.4 — Dictionaries *(coming soon)*

## 🛠️ Tools Used

- **VS Code** with Python extension and Jupyter Notebook support
- **Jupyter Notebook** (.ipynb) for interactive learning

## 📝 License

This project is for educational purposes.