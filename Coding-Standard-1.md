# Coding Conventions and Guidelines

*Python Coding Standards — Project Reference*

**Project:** Lost & Found Management System
**Scope:** Naming • Code Layout • Documentation • Access Modifiers • Coding Standard Choice

## Prepared by

| Name | Student ID |
|---|---|
| Md Sanaul Islam Zihad | 2311774042 |

---

## Table of Contents

- [What is a Coding Standard?](#what-is-a-coding-standard)
- [Why We Use PEP 8](#why-we-use-pep-8)
- [Naming Convention](#naming-convention)
  - [1. General](#1-general)
  - [2. Packages & Modules](#2-packages--modules)
  - [3. Classes](#3-classes)
  - [4. Variables](#4-variables)
  - [5. Constants](#5-constants)
  - [6. Methods & Functions](#6-methods--functions)
  - [7. Exception Names](#7-exception-names)
  - [8. Specific Names](#8-specific-names)
- [Code Layout](#code-layout)
  - [1. Indentation](#1-indentation)
  - [2. Maximum Line Length & Line Breaks](#2-maximum-line-length--line-breaks)
  - [3. Blank Lines](#3-blank-lines)
  - [4. Whitespace in Expressions and Statements](#4-whitespace-in-expressions-and-statements)
- [Documentation, Comments & Access Modifiers](#documentation-comments--access-modifiers)
  - [1. Documentation Strings](#1-documentation-strings)
  - [2. Comments](#2-comments)
  - [3. Access Modifiers](#3-access-modifiers)
- [PEP 8 vs. Google Python Style Guide](#pep-8-vs-google-python-style-guide)
  - [Comparison Table](#comparison-table)
  - [Code Example — Imports](#code-example--imports)
  - [Code Example — Docstrings](#code-example--docstrings)
  - [Code Example — Exception Handling](#code-example--exception-handling)
  - [Why PEP 8 Is the Best Fit for This Project](#why-pep-8-is-the-best-fit-for-this-project)
- [References](#references)

---

## What is a Coding Standard?

A **coding standard** is a set of guidelines, rules, and conventions that developers agree to follow when writing source code for a project. It covers things like how to name variables and classes, how to indent and format code, how to write comments and documentation, and how to structure files and modules.

A coding standard is not about enforcing one "correct" way to write logic — it's about consistency. When every member of a team writes code in the same style, the codebase becomes easier to read, easier to review, easier to debug, and easier to maintain, even for someone who didn't originally write that part of the code.

For a team project like the **Lost & Found Management System**, where multiple developers contribute to the same codebase, a shared coding standard ensures that:

- Code written by different team members looks and feels consistent.
- New contributors can understand the codebase faster.
- Code reviews focus on logic and design, not formatting arguments.
- Bugs caused by unclear or inconsistent naming/structure are reduced.

## Why We Use PEP 8

**PEP 8** (Python Enhancement Proposal 8) is the official style guide for Python code, written by Guido van Rossum, Barry Warsaw, and Nick Coghlan. It is the most widely adopted coding standard in the Python ecosystem, and our team chose it as the primary coding standard for this project for the following reasons:

- **Official & industry-standard:** PEP 8 is maintained by the Python core development team and is the de facto standard followed by the vast majority of Python projects, libraries, and frameworks.
- **Simple and easy to learn:** Its rules are straightforward and well documented, making it easy for a small student team to learn and apply consistently within a limited project timeline.
- **Django compatibility:** Since our project uses Django, and Django's own coding style is built directly on top of PEP 8, following PEP 8 keeps our code naturally aligned with the framework's conventions.
- **Tool support:** PEP 8 is directly supported by common Python tools such as `flake8`, `pylint`, `autopep8`, and `black`, so our code can be checked and auto-formatted with minimal extra configuration.
- **Right amount of structure:** PEP 8 provides enough structure for consistency and readability without the heavier overhead (mandatory type hints, strict docstring formats, forbidden bare `except`) that larger, enterprise-style guides like Google's require — overhead that isn't necessary for a single-semester, 4-member academic project.

A detailed side-by-side comparison of PEP 8 against the Google Python Style Guide, along with the full reasoning behind this choice, is provided later in this document under [PEP 8 vs. Google Python Style Guide](#pep-8-vs-google-python-style-guide).

---

## Naming Convention

### 1. General

- Avoid using names that are too general or too wordy.
  - **✗ Bad Practice:** `data_structure`, `my_list`, `info_map`, `dictionary_for_the_purpose_of_storing_data_representing_word_definitions`
  - **✓ Good Practice:** `user_profile`, `menu_options`, `word_definitions`
- When using CamelCase names, capitalize all letters of an abbreviation (e.g. `HTTPServer`).

### 2. Packages & Modules

- Package/module names should be all lower case, short, and one word where possible.
- If multiple words are needed, separate them with an underscore.

```python
# Correct
import data_utils
import reportgen
```

### 3. Classes

- Class names follow PascalCase.

```python
class Faculty(models.Model):
    name = models.CharField(max_length=200, null=True)

    def __str__(self):
        return self.name
```

- Model classes use PascalCase and end with "Model". Example: `class ProductModel`
- Form classes use camelCase and end with "Form". Example: `signUpForm`, `productForm`
- Model attribute names start with `m_`. Example: `m_productId`, `m_productName`
- Form attribute names start with `f_`. Example: `f_productId`, `f_quantity`

### 4. Variables

- Instance and global variables use `lower_case_with_underscores` (snake_case). Example: `exam_roll`, `student_id`, `price_of_tea_in_china`
- Boolean-type variables start with "is / has / have". Example: `is_student = True`
- Non-public instance variables begin with a single underscore.

```python
class Sample:
    def __init__(self):
        self.foo = "lorem"
        self._bar = "ipsum"
```

### 5. Constants

- Constants are usually module-level and fully capitalized, with underscores separating words.

```python
MAX_OVERFLOW = 100
TOTAL_STUDENTS = 0
```

### 6. Methods & Functions

- Method/function names are lowercase (single word) or snake_case (multiple words).

```python
def student_account(request):
    student = request.user.student
    form = StudentForm(instance=student)

def my_function():
    print("Hello from a function")
```

- Non-public methods begin with a single underscore.
- Instance methods must have their first argument named `self`.

### 7. Exception Names

- Exceptions are classes, so PascalCase applies — with the suffix "Error" when it represents an error. Example: `class ValidationError`

### 8. Specific Names

- "Is" prefix for Boolean variables/methods. Example: `isSet`, `isVisible`, `isOpen`
- Plural forms for collections. Example: `int values[]`
- "n" prefix for a count of objects. Example: `nPoints`, `nLines`

---

## Code Layout

### 1. Indentation

- Use 4 spaces per indentation level; spaces are preferred over tabs.

```python
# Add 4 spaces to distinguish arguments from the rest.
def long_function_name(
        var_one, var_two, var_three,
        var_four):
    print(var_one)
```

- Also applies to conditionals. Example:

```python
if (this_is_one_thing and
        that_is_another_thing):
    do_something()
```

### 2. Maximum Line Length & Line Breaks

- Limit all lines to a maximum of 79 characters and indent continuation lines appropriately.
- Breaking before or after a binary operator is allowed as long as it is consistent locally (Knuth's style is suggested for new code).

```python
# Correct — easy to match operators with operands
income = (gross_wages
          + taxable_interest
          + (dividends - qualified_dividends)
          - ira_deduction
          - student_loan_interest)
```

### 3. Blank Lines

- Surround top-level function and class definitions with two blank lines.
- Method definitions inside a class are surrounded by a single blank line.
- Extra blank lines may sparingly separate related groups of functions; they can be omitted between related one-liners.
- Use blank lines inside functions sparingly, to mark logical sections.

### 4. Whitespace in Expressions and Statements

- Avoid extraneous whitespace immediately inside parentheses, brackets, or braces:

```python
# Correct
spam(ham[1], {eggs: 2})

# Wrong
spam( ham[ 1 ], { eggs: 2 } )
```

- Avoid whitespace between a trailing comma and the closing parenthesis:

```python
# Correct
foo = (0,)

# Wrong
bar = (0, )
```

- Avoid whitespace immediately before a comma, semicolon, or colon:

```python
# Correct
if x == 4: print(x, y); x, y = y, x

# Wrong
if x == 4 : print(x , y) ; x , y = y , x
```

- Keep exactly one space on each side of a binary operator; use judgment for whitespace around lower-priority operators:

```python
# Correct
i = i + 1
submitted += 1
x = x*2 - 1
hypot2 = x*x + y*y
c = (a+b) * (a-b)
```

---

## Documentation, Comments & Access Modifiers

### 1. Documentation Strings

- Write docstrings for all public modules, functions, classes, and methods. Non-public methods don't need docstrings, but should have a short comment after the `def` line.

```python
"""Return a foobang.

Optional plotz says to frobnicate the bizbaz first.
"""
```

- Keep the closing triple-quote on the same line for one-liner docstrings:

```python
"""Return an ex-parrot."""
```

### 2. Comments

- Comments that contradict the code are worse than no comments — keep comments up to date as the code changes.

```python
x = x + 1  # Increment x
```

### 3. Access Modifiers

- **Public:** members declared public are accessible from anywhere. All members are public by default.
- **Protected:** add a single leading underscore `_` to the member name.

```python
class Student:
    # protected data members
    _name = None
    _roll = None
    _branch = None

    def __init__(self, name, roll, branch):
        self._name = name
        self._roll = roll
        self._branch = branch

    # protected member function
    def _display_roll_and_branch(self):
        print("Roll: ", self._roll)
        print("Branch: ", self._branch)
```

- **Private:** add a double leading underscore `__` to the member name.

```python
class Geek:
    # private members
    __name = None
    __roll = None
    __branch = None

    def __init__(self, name, roll, branch):
        self.__name = name
        self.__roll = roll
        self.__branch = branch

    # private member function
    def __display_details(self):
        print("Name: ", self.__name)
        print("Roll: ", self.__roll)
        print("Branch: ", self.__branch)
```

---

## PEP 8 vs. Google Python Style Guide

Two Python coding standards were reviewed for this project: **PEP 8** (the official Python style guide) and the **Google Python Style Guide** (Google's internal standard, released publicly). The table below compares them, followed by code examples that show where the two differ.

### Comparison Table

| Aspect | PEP 8 | Google Python Style Guide |
|---|---|---|
| Origin | Official Python style guide, maintained by Python core developers | Google's internal style guide, released publicly for Python code |
| Line length | 79 characters | 80 characters |
| Indentation | 4 spaces | 4 spaces (same) |
| Imports | Allows wildcard imports (`from x import *`) in limited cases | Wildcard imports strictly forbidden; imports must be grouped and sorted |
| Docstrings | Recommended for public modules/classes/functions | Mandatory, with a strict Args/Returns/Raises format |
| Type hints | Optional, not enforced | Strongly encouraged for most new code |
| Exception handling | General guidance; bare `except` discouraged but not strictly banned | Bare `except:` is strictly forbidden |
| Scope / audience | General-purpose, fits any Python project of any size | Designed for large-scale, enterprise codebases with many contributors |
| Django compatibility | Django Coding Style is built directly on top of PEP 8 | Not specifically aligned with Django's own style guide |
| Learning curve for a student team | Simple, widely taught, easy to adopt quickly | More rules to learn and enforce; heavier for a small project |

### Code Example — Imports

**PEP 8** (allows wildcard imports in limited cases):

```python
# Allowed under PEP 8 in some cases
from module import *
```

**Google Style** (wildcard imports strictly forbidden; imports grouped and sorted):

```python
# Correct under Google Style
import os
import sys

from myapp.models import Item
from myapp.models import Claim
```

### Code Example — Docstrings

**PEP 8** (docstring is recommended, free-form):

```python
def get_item(item_id):
    """Return the item matching the given id."""
    return Item.objects.get(id=item_id)
```

**Google Style** (docstring is mandatory, with a strict Args/Returns format):

```python
def get_item(item_id):
    """Return the item matching the given id.

    Args:
        item_id: The primary key of the item to fetch.

    Returns:
        The Item object matching item_id.
    """
    return Item.objects.get(id=item_id)
```

### Code Example — Exception Handling

**PEP 8** (bare except is discouraged, but not strictly forbidden):

```python
try:
    process_claim(claim)
except:
    pass
```

**Google Style** (bare except is strictly forbidden — a specific exception must be caught):

```python
try:
    process_claim(claim)
except ClaimValidationError as e:
    log_error(e)
```

### Why PEP 8 Is the Best Fit for This Project

- Our project is a small, academic, team-based Django application — not a large enterprise codebase — so PEP 8's simpler, general-purpose rules are enough without the extra overhead of Google Style's stricter requirements (mandatory type hints, mandatory structured docstrings, strict import grouping).
- PEP 8 is the official, universally recognized standard for Python, so it is easier for all four team members to learn, follow, and review consistently within our project timeline.
- Django Coding Style — which we are also following — is itself built directly on top of PEP 8, so adopting PEP 8 keeps our code automatically aligned with Django's own conventions. Google Style is not specifically designed around Django, so it does not offer the same natural fit.
- PEP 8 is directly supported by common Python tools (`flake8`, `pylint`, `autopep8`, `black`), making it simple for us to check and auto-format our code without extra configuration.
- Google Style's stricter rules (e.g. mandatory type hints, forbidding bare `except`, enforced docstring formats) are better suited to large, multi-team production systems where strict enforcement prevents bugs at scale — that overhead is unnecessary for a single-semester, 4-member student project.
- **Conclusion:** PEP 8 gives us clean, consistent, and readable code with the least friction for our team size and project scope, which is why it was chosen as our project's primary coding standard.

---

## References

1. [https://peps.python.org/pep-0008/](https://peps.python.org/pep-0008/)
2. [https://google.github.io/styleguide/pyguide.html](https://google.github.io/styleguide/pyguide.html)
3. [https://visualgit.readthedocs.io/en/latest/pages/naming_convention.html](https://visualgit.readthedocs.io/en/latest/pages/naming_convention.html)
4. [https://www.geeksforgeeks.org/access-modifiers-in-python-public-private-and-protected/](https://www.geeksforgeeks.org/access-modifiers-in-python-public-private-and-protected/)
