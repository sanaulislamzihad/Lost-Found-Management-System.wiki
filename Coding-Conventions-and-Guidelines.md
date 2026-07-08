# Coding Conventions and Guidelines

*Python Coding Standards — Project Reference*

**Project:** Lost & Found Management System
**Scope:** Naming • Code Layout • Documentation • Access Modifiers

## Prepared by

| Name | Student ID |
|---|---|
| Md Sanaul Islam Zihad | 2311774042 |

---

## Table of Contents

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
- [References](#references)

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

## References

1. [https://peps.python.org/pep-0008/](https://peps.python.org/pep-0008/)
2. [https://visualgit.readthedocs.io/en/latest/pages/naming_convention.html](https://visualgit.readthedocs.io/en/latest/pages/naming_convention.html)
3. [https://www.geeksforgeeks.org/access-modifiers-in-python-public-private-and-protected/](https://www.geeksforgeeks.org/access-modifiers-in-python-public-private-and-protected/)
