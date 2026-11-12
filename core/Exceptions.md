# Python Exception Handling: Interview Questions

## 1. What is exception handling?

Exception handling lets a program respond to runtime errors instead of stopping
unexpectedly. Python provides four commonly used keywords:

- `try` contains code that may raise an exception.
- `except` handles an exception.
- `else` runs if the `try` block finishes without an exception.
- `finally` runs whether an exception occurred or not, and is often used for
  cleanup.

## 2. Explain exception handling with an example

```python
try:
    numerator = int(input("Enter numerator: "))
    denominator = int(input("Enter denominator: "))
    result = numerator / denominator
except ValueError:
    print("Please enter valid integers.")
except ZeroDivisionError:
    print("Cannot divide by zero.")
else:
    print("Result:", result)
finally:
    print("Execution completed.")
```

If both inputs are valid and the denominator is nonzero, the result is printed
and the `else` block runs. Invalid input raises `ValueError`; a zero denominator
raises `ZeroDivisionError`. In either case, the matching `except` block runs.
The `finally` block runs in all these cases.

## 3. What are some common exceptions?

Python has built-in exceptions and supports user-defined exceptions.

| Exception | Explanation |
| --- | --- |
| `ValueError` | A value is inappropriate for the expected operation |
| `TypeError` | An operation is used with an incompatible type |
| `ZeroDivisionError` | A number is divided by zero |
| `IndexError` | A sequence index is out of range |
| `KeyError` | A dictionary key does not exist |
| `FileNotFoundError` | A requested file does not exist |
| `AttributeError` | An object does not have the requested attribute |
| `ImportError` | An import operation fails |

Example:

```python
numbers = [10, 20, 30]

try:
    print(numbers[5])
except IndexError as error:
    print("Error:", error)
```

The handler reports that the list index is out of range.

## 4. What is the difference between `except` and `finally`?

`except` handles an exception. `finally` runs whether or not an exception
occurred and is commonly used for cleanup.

```python
try:
    print(10 / 0)
except ZeroDivisionError:
    print("Exception handled")
finally:
    print("Cleanup executed")
```

Output:

```text
Exception handled
Cleanup executed
```

## 5. What is the difference between `raise` and `try`/`except`?

`raise` explicitly signals an exception. A `try`/`except` statement catches and
handles an exception.

```python
def check_age(age):
    if age < 18:
        raise ValueError("Age must be 18 or above")
    return True


try:
    check_age(16)
except ValueError as error:
    print(error)
```

Here, `raise` signals the invalid age, and the `except` block handles it.

## 6. What is a custom exception?

A custom exception is a user-defined exception, usually created by inheriting
from Python's `Exception` class. It can describe an application-specific error
more clearly than a generic built-in exception.

```python
class InvalidSalaryError(Exception):
    pass


def calculate_salary(salary):
    if salary < 0:
        raise InvalidSalaryError("Salary cannot be negative")
    return salary


try:
    print(calculate_salary(-5000))
except InvalidSalaryError as error:
    print(error)
```

## 7. What happens if an exception is not handled?

If an exception is not handled by the current code or a calling function,
Python stops the current execution path and displays a traceback describing
the exception.

```python
print(10 / 0)
print("Hello")
```

The first statement raises an unhandled `ZeroDivisionError`, so the second
statement does not run.

## 8. Can we use multiple `except` blocks?

Yes. Separate `except` blocks can handle different exception types.

```python
try:
    value = int("abc")
    print(10 / value)
except ValueError:
    print("Invalid conversion")
except ZeroDivisionError:
    print("Division by zero")
```

Only the `ValueError` handler runs because the conversion fails before the
division.

## 9. What are some exception-handling best practices?

1. Catch specific exceptions instead of using a broad `except`.
2. Avoid empty `except` blocks; they can hide errors.
3. Keep the `try` block focused on operations that may fail.
4. Use meaningful error messages and appropriate logging.
5. Use `raise` when an error should be propagated to the caller.
6. Use a `with` statement to manage resources such as files.

Example:

```python
try:
    with open("data.txt", "r") as file:
        content = file.read()
except FileNotFoundError:
    print("File not found")
```

The `with` statement closes the file when the block exits, including when an
exception occurs.

## 10. Practice question

**Question:** What is printed, and why?

```python
try:
    print("A")
    result = 10 / 0
    print("B")
except ZeroDivisionError:
    print("C")
else:
    print("D")
finally:
    print("E")
```

Choose one:

- A, B, C, D, E
- A, C, E
- A, C, D, E
- A, E

**Correct answer: A, C, E**

- `A` prints before the division.
- The division raises `ZeroDivisionError`, so `B` is skipped.
- The `except` block prints `C`.
- The `else` block is skipped because an exception occurred.
- The `finally` block prints `E`.

> **Interview tip:** Start with the definition, explain `try`, `except`,
> `else`, and `finally`, then give an example and mention best practices.
