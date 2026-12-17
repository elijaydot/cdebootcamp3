# CDE Bootcamp 3.0: Python Mastery — Functions (`def`, `*args`, `**kwargs`), `return` vs. `print`, Scope, Modules & Data Structures

> *"Imagine writing a bank ATM withdrawal script that runs for the first customer in the morning, finishes its job, and goes to sleep—refusing to work for the next 49 customers waiting in line. Functions turn one-off scripts into reusable, modular engines; `return` hands computed values back to your pipeline instead of just printing to a screen; and modules let you import battle-tested tools instead of washing and blanching raw spinach from scratch."*
>
> — **CDE Python Instructor**

**Duration:** ~128 Minutes

**Curriculum Module:** Python Programming Fundamentals & Data Engineering Readiness — Reusable Functions (`def`), Positional/Keyword/Default Arguments, `*args` & `**kwargs` Packing/Unpacking, `print()` vs. `return` & Tuple Unpacking, Local vs. Global Variable Scope, Docstrings (`__doc__` & `help()`), Built-In & Custom Modules/Packages, Methods vs. Attributes, and Deep-Dive Data Structures (The List Copy Trap & List Comprehensions)

---

## Executive Overview & Class Atmosphere

Building on prior sessions covering primitive variables, lists, tuples, dictionaries, sets, conditional `if` statements, and `for` loops, this high-energy, interactive Python masterclass introduced the core building blocks of modular software engineering: **Functions, Modules, and Packages**.

Using vivid, unforgettable analogies—like a smart front-door voice-recognition greeter, bank ATM transactions, and buying pre-washed frozen spinach at the mall instead of prepping raw leaves from scratch—the instructor demonstrated why copy-pasting blocks of code is unsustainable and how **`def` functions** encapsulate logic for infinite reuse. The session also tackled common beginner pitfalls, including why `print()` returns `None`, how `*args` and `**kwargs` handle dynamic inputs, why local variables vanish when a function exits, and how mutating a copied list accidentally corrupts the original list in memory.

---

## Part 1: Why Functions Exist — The Reusability Problem

Without functions, a Python script executes sequentially from top to bottom once and stops:

```
WITHOUT FUNCTIONS (One-Off Execution):
[ Customer 1 Knocks ] ──► Code checks name & greets ──► Script reaches end & STOPS!
[ Customer 2 Knocks ] ──► ❌ Nothing happens! Must copy-paste 5,000 lines of code!

WITH FUNCTIONS (`def greet_visitor(name, location):`):
[ Function Defined Once in Memory (Sleeping until called) ]
       │
       ├──► Call 1: greet_visitor("Zainab", "Lagos")   ──► "Good morning Zainab in Lagos!"
       ├──► Call 2: greet_visitor("Salome", "London")  ──► "Good morning Salome in London!"
       └──► Call 3: greet_visitor("Leila", "Berlin")   ──► "Good morning Leila in Berlin!"
```

* **Definition:** A **Function** is a named, reusable block of code designed to perform a specific task whenever called (`invoked`), eliminating redundancy and making code modular and readable.
* **Syntax:** Declared using the **`def`** keyword followed by the function name, parentheses `()`, and a colon `:`, with the body indented underneath:
  ```python
  def greet():
      print("Hello, World!")

  # Calling (waking up) the function anywhere in your script:
  greet()
  ```

---

## Part 2: Function Parameters & Arguments (The 4 Input Patterns)

Parameters are placeholders defined inside the function's parentheses; **Arguments** are the actual values passed when calling the function.

### 1. Non-Default (Required) Positional Arguments
* Callers **must** supply every required argument in the exact order defined, or Python raises a `TypeError`:
  ```python
  def add_numbers(a, b):
      return a + b

  add_numbers(15, 10)  # Returns 25
  # add_numbers(15)    # ❌ TypeError: missing 1 required positional argument: 'b'
  ```

### 2. Default Arguments (Fallback Values)
* Assign a fallback value inside the `def` signature. If the caller omits that argument, Python uses the default; if provided, the caller's value overrides it:
  ```python
  def greet_user(name, greeting="Hello"):
      print(f"{greeting}, {name}!")

  greet_user("Alice")               # Uses default -> "Hello, Alice!"
  greet_user("Salome", "What's up") # Overrides default -> "What's up, Salome!"
  ```

### 3. Positional vs. Keyword Arguments (Order Matters!)
* Python does not understand human names—it maps positional arguments strictly by index (`0`, `1`, `2`). Calling `greet_user("Madam", "Josephine")` prints `"Josephine, Madam!"`.
* To pass arguments in any order safely, specify **Keyword Arguments** explicitly:
  ```python
  greet_user(greeting="Good morning", name="Josephine")  # -> "Good morning, Josephine!"
  ```

### 4. `*args` & `**kwargs` — Handling Unlimited Dynamic Inputs

When you don't know in advance how many inputs a user or pipeline will supply (e.g., a student registering 2 courses vs. 7 courses, or database connection parameters):

| Syntax | Full Name | Collects Arguments As | Use Case & Unpacking Behavior |
| :--- | :--- | :--- | :--- |
| **`*args`** *(1 Star)* | Arbitrary Positional Arguments | **Tuple** (`tuple`) | Collects any number of positional values. Use `*my_list` when calling a function to **unpack** a list into individual arguments! |
| **`**kwargs`** *(2 Stars)* | Arbitrary Keyword Arguments | **Dictionary** (`dict`) | Collects any number of `key=value` pairs. Loop through `.items()` to inspect keys and values. |

```python
# *args Example: Collecting unlimited positional items
def register_courses(*courses):
    for course in courses:
        print(f"Enrolled in: {course}")

register_courses("Math", "Statistics")
register_courses("Economics", "Physics", "Chemistry", "Biology", "Data Engineering")

# Unpacking a list into *args using the * operator:
student_courses = ["Python", "SQL", "Docker", "AWS"]
register_courses(*student_courses)  # Unpacks list into 4 separate arguments!

# **kwargs Example: Collecting unlimited key-value configuration pairs
def connect_database(**db_config):
    for key, value in db_config.items():
        print(f"{key} -> {value}")

connect_database(host="postgres_cont", port=5432, database="cde_warehouse", user="postgres")
```

---

## Part 3: `print()` vs. `return` & Multiple Return Values

One of the most critical rules in Python programming:

> **`print()` displays text to a human on the screen and returns `None`. `return` hands an actual data value back to your Python code so you can store it in a variable and use it downstream—and immediately exits the function!**

```python
def add_and_print(a, b):
    print(a + b)

def add_and_return(a, b):
    return a + b

x = add_and_print(3, 4)   # Prints 7 to screen, but x is `None`!
y = add_and_return(3, 4)  # Silent on screen, but y holds integer `7`!

# print(x + 2)  # ❌ CRASHES: TypeError: unsupported operand type(s) for +: 'NoneType' and 'int'
print(y + 2)    # ✅ Works cleanly -> 9
```

### Returning Multiple Values & Tuple Unpacking
* A Python function can return multiple values separated by commas (`return total, average, biggest`).
* Python automatically packs multiple returned values into an **immutable `tuple`** (preventing accidental mutation or data leakage), which you can unpack directly into separate variables:
  ```python
  def summarize_sales(numbers):
      total = sum(numbers)
      average = total / len(numbers)
      biggest = max(numbers)
      return total, average, biggest

  # Tuple unpacking into 3 variables:
  sales_total, sales_avg, max_sale = summarize_sales([10, 20, 27])
  ```

---

## Part 4: Variable Scope — Local vs. Global

* **Local Scope:** Variables created inside a `def` function exist **only inside that function's memory** while it runs. The moment the function finishes, local variables are destroyed—protecting the rest of your program from accidental side effects.
* **Global Scope:** Variables defined outside all functions can be read anywhere in the script, though modifying them inside functions (`global` keyword) is discouraged in production data pipelines.

```python
count = 10  # Global variable

def update_count():
    count = 99  # Local variable (lives and dies inside update_count)
    print("Inside function:", count)

update_count()                 # Prints: Inside function: 99
print("Outside function:", count)  # Prints: Outside function: 10 (Global untouched!)
```

---

## Part 5: Self-Documenting Code — Docstrings & `help()`

Professional engineers never force teammates to read 500 lines of source code just to figure out how to call a function. Adding a **Docstring** (triple-quoted string `"""..."""` on the first line inside `def`) attaches built-in documentation directly to the function object:

```python
def clean_amount(value):
    """
    Cleans a messy currency string and converts it into a float.
    Returns 0.0 if the input cannot be parsed.
    """
    try:
        return float(str(value).replace("$", "").replace(",", "").strip())
    except ValueError:
        return 0.0

# Inspect documentation programmatically anywhere:
help(clean_amount)
print(clean_amount.__doc__)
```

---

## Part 6: Modules, Packages & Smart `import` Hygiene

Using the **Fresh Spinach vs. Frozen Mall Spinach** analogy, the instructor showed how Python organizes reusable code:

1. **Built-In Modules:** Pre-installed libraries shipped with Python (`math`, `datetime`, `os`, `random`).
2. **Custom Modules:** Any `.py` file you create (e.g., `helpers.py`) containing reusable functions can be imported into another script via `import helpers`.
3. **Packages:** Directories containing multiple related `.py` modules alongside an `__init__.py` file (e.g., `pandas`, `requests`, `psycopg2`).

### The Soup Pot Import Rule (`import math` vs. `from math import sqrt`):
* **`import math`** brings the entire pot of 50 meats into memory—heavier footprint, requires prefixing (`math.sqrt(16)`).
* **`from math import sqrt, cos`** scoops out *only* the exact two functions you need—keeping scripts lean and clean.
* **Avoid `from math import *`:** Importing everything with `*` pollutes your namespace and risks silently overwriting your own variable/function names.

---

## Part 7: Deep-Dive Data Structures — Methods, Copy Traps & Comprehensions

To prepare students for real-world file handling and `pandas` data wrangling, the instructor distributed an advanced Data Structures reference covering:

1. **Functions vs. Methods vs. Attributes:**
   * **Function:** Stands alone (`len(my_list)`, `print("hi")`).
   * **Method:** Attached to an object with a dot and requires parentheses `()` to execute (`my_list.append("mango")`, `"hello".upper()`).
   * **Attribute:** Attached to an object with a dot with *no* parentheses—returns stored metadata (`df.shape`, `func.__doc__`).
2. **The List Copy Trap (Memory Reference Bug):**
   * Writing `backup = original` does **not** create a new list—both variables point to the exact same memory address! Appending to `backup` mutates `original` too.
   * **3 Safe Ways to Copy a List:**
     1. `backup = original.copy()`
     2. `backup = original[:]` (full slice)
     3. `backup = list(original)`
3. **List Comprehensions (One-Line Loops):**
   * Compact syntax for transforming and filtering lists in a single line:
     ```python
     sales = [100, 250, 400, 50]
     # Traditional loop vs. List Comprehension:
     doubled_large_sales = [amount * 2 for amount in sales if amount >= 100]
     # Result: [200, 500, 800]
     ```

> 🔗 **Official Python Docs:** [Python 3 Tutorial — Defining Functions](https://docs.python.org/3/tutorial/controlflow.html#defining-functions)  
> 🔗 **Python Modules Docs:** [Python 3 Tutorial — Modules & Packages](https://docs.python.org/3/tutorial/modules.html)

---

## Part 8: Comprehensive Student Q&A Index

| Student | Core Question | Instructor's Technical Clarification |
| :--- | :--- | :--- |
| **Josephine Adah** | *What is the exact difference between `print()` and `return` inside a function?* | `print()` only displays text on the console for humans and returns `None`. `return` outputs an actual value back to your Python program so you can assign it to a variable (`x = func()`) and use it in downstream calculations. |
| **Salome** | *If a function is written with 3 parameters (`course1, course2, course3`), how can a student with 5 courses use it?* | Replace fixed parameters with `*courses` (`*args`). Python collects any number of positional arguments into a tuple, allowing 1, 2, or 50 items seamlessly. |
| **Student** | *In what sequence do we write a function, variables, and calls?* | Always define the function (`def my_func(): ...`) **above/before** the line where you call it (`my_func()`), because Python reads scripts sequentially from top to bottom. |
| **Fisayo** | *If a function calculates multiple variables inside its body (`total`, `average`, `biggest`), does it automatically return all of them?* | **No.** A function returns **only** what you explicitly list after the `return` keyword—tailored strictly to what your business use case requires. |
| **Efeoghene Oghenechovwen** | *When a function returns multiple values (`return total, average, biggest`), what data type does Python return?* | Python automatically packs multiple comma-separated return values into an **immutable `tuple`**, which prevents accidental modification and allows clean variable unpacking (`a, b, c = func()`). |
| **Loretta Anyika** | *Can a variable created inside a function be accessed outside that function?* | **No.** Variables defined inside a function have **Local Scope** and disappear as soon as the function finishes executing. To use a computed value outside, you must `return` it. |

---

## Part 9: Hands-On Lab & Practice Exercises — Step-by-Step Guide

Run this self-contained Python lab locally (in VS Code or Jupyter Notebook) to practice building custom modules, testing `*args`/`**kwargs`, avoiding the list copy trap, and verifying `return` vs. `print`.

### Demo 1: Building a Custom Data Cleaning Module (`cleaner_utils.py`)

#### Step 1: Create the Custom Module File (`cleaner_utils.py`)
Create a file named `cleaner_utils.py` containing documented, reusable data engineering functions:

```python
"""
cleaner_utils.py - Custom Data Engineering Utility Module
"""

def clean_currency(raw_value, default=0.0):
    """
    Strips currency symbols and commas from a string and returns a float.
    Falls back to `default` if parsing fails.
    """
    try:
        cleaned = str(raw_value).replace("$", "").replace("₦", "").replace(",", "").strip()
        return float(cleaned)
    except (ValueError, TypeError):
        return default


def summarize_metrics(*amounts):
    """
    Accepts any number of numeric amounts (*args) and returns
    a tuple of (total, average, max_value).
    """
    if not amounts:
        return 0.0, 0.0, 0.0
    total = sum(amounts)
    average = round(total / len(amounts), 2)
    biggest = max(amounts)
    return total, average, biggest


def log_pipeline_metadata(**metadata):
    """
    Accepts arbitrary key-value pairs (**kwargs) and prints formatted run metadata.
    """
    print("--- Pipeline Execution Metadata ---")
    for key, val in metadata.items():
        print(f"  {key.upper()}: {val}")
```

#### Step 2: Import and Execute the Module in `main_pipeline.py`
Create a second file `main_pipeline.py` in the same folder:

```python
# Selective import from our custom module
from cleaner_utils import clean_currency, summarize_metrics, log_pipeline_metadata

# 1. Inspect Docstring using built-in help()
help(clean_currency)

# 2. Clean raw messy strings using List Comprehension
raw_sales = ["$1,200.50", "₦450.00", "INVALID", "$89.99", "$3,100.00"]
cleaned_sales = [clean_currency(val) for val in raw_sales]
print("Cleaned Sales List:", cleaned_sales)

# 3. Unpack list into *args and unpack returned tuple
total_rev, avg_rev, top_sale = summarize_metrics(*cleaned_sales)
print(f"Total: {total_rev} | Average: {avg_rev} | Highest Sale: {top_sale}")

# 4. Pass dynamic keyword arguments (**kwargs)
log_pipeline_metadata(
    pipeline="daily_sales_etl",
    environment="production",
    records_processed=len(cleaned_sales),
    status="SUCCESS"
)

# 5. Verify Safe List Copying vs. Reference Trap
safe_backup = cleaned_sales.copy()
safe_backup.append(9999.99)
print("Original remains safe:", len(cleaned_sales), "| Backup modified:", len(safe_backup))
```

#### Step 3: Run the Script in Your Terminal
```bash
python main_pipeline.py
```
* **Expected Output:** Displays the `clean_currency` docstring, prints `[1200.5, 450.0, 0.0, 89.99, 3100.0]`, computes `Total: 4840.49 | Average: 968.1 | Highest Sale: 3100.0`, logs all 4 metadata keys, and confirms `cleaned_sales` remained untouched when `safe_backup` was modified.