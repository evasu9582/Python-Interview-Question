## 1. What is exception handling in Python?

Interview answer:

Exception handling in Python is a mechanism used to handle runtime errors so that a program can continue executing or terminate gracefully instead of crashing unexpectedly.

Python provides four main keywords for exception handling:

- `try` — contains code that may raise an exception.
- `except` — handles the exception.
- `else` — executes when no exception occurs in the `try` block.
- `finally` — executes whether an exception occurs or not, typically for cleanup.

## 2. Explain with an example

    try:    
        a = int(input("Enter numerator: "))    
        b = int(input("Enter denominator: "))   
        result = a / b
    except ValueError:    
        print("Please enter valid integers.")
    except ZeroDivisionError:    
        print("Cannot divide by zero.")
    else:    
        print("Result:", result)
    finally:    
        print("Execution completed.")


How to explain this in an interview:

"If the user enters valid integers and the denominator is not zero, the result is printed and the `else` block executes. If the user enters invalid input, a `ValueError` is caught. If the denominator is zero, a `ZeroDivisionError` is caught. The `finally` block executes in all these cases."

## 3. What are the different types of exceptions?

Python exceptions can be built-in or user-defined.

| Exception           | Explanation                                  |
| ------------------- | -------------------------------------------- |
| `ValueError`        | Correct type, but an invalid value           |
| `TypeError`         | Operation performed on an incompatible type  |
| `ZeroDivisionError` | Division by zero                             |
| `IndexError`        | List or sequence index out of range          |
| `KeyError`          | Dictionary key does not exist                |
| `FileNotFoundError` | Requested file does not exist                |
| `AttributeError`    | Object does not have the requested attribute |
| `ImportError`       | Import operation fails                       |

Example:

```
numbers = [10, 20, 30]try:    print(numbers[5])except IndexError as e:    print("Error:", e)
```

Output will indicate that the list index is out of range.

## 4. What is the difference between `except` and `finally`?

Interview answer:

"`except` is used to handle a specific exception when it occurs. `finally` is used to execute cleanup code regardless of whether an exception occurs, such as closing a resource."

```
try:    
    print(10 / 0)
except ZeroDivisionError:    
    print("Exception handled")
finally:    
    print("Cleanup executed")
```

Output:

```
Exception handled
Cleanup executed
```

## 5. What is the difference between `raise` and `try-except`?

Interview answer:

"`try-except` is used to catch and handle exceptions, whereas `raise` is used to explicitly trigger an exception."

```
def check_age(age):    
    if age < 18:
        raise ValueError("Age must be 18 or above")    
    return True
    
try:    
    check_age(16)
except ValueError as e:
    print(e)
```

Here, `raise` generates the exception, and `except` handles it.

## 6. What is a custom exception?

Interview answer:

"A custom exception is a user-defined exception created by inheriting from Python's `Exception` class. It allows us to represent application-specific errors clearly."

```
class InvalidSalaryError(Exception):    
    pass
def calculate_salary(salary):    
    if salary < 0:        
        raise InvalidSalaryError("Salary cannot be negative")    
    return salary
try:    
    print(calculate_salary(-5000))
except InvalidSalaryError as e:    
    print(e)
```

This is useful when built-in exceptions don't clearly describe a business rule violation.

## 7. What happens if an exception is not handled?

Interview answer:

"If an exception is not handled by the current code or any enclosing caller, Python terminates the current execution path and displays a traceback describing the exception."

```
print(10 / 0)
print("Hello")
```

The second statement will not execute because the first statement raises an unhandled `ZeroDivisionError`.

## 8. Can we use multiple `except` blocks?

Yes. We can handle different exceptions separately.

```
try:    
    x = int("abc")    
    print(10 / x)
except ValueError:    
    print("Invalid conversion")
except ZeroDivisionError:    
    print("Division by zero")
```

Only the `ValueError` handler executes because the conversion fails before the division.

## 9. What are the best practices for exception handling?

A strong interview answer includes these points:

1. Catch specific exceptions rather than using a broad `except`.
2. Avoid empty `except` blocks because they hide errors.
3. Keep the `try` block focused on operations that may fail.
4. Use meaningful error messages and appropriate logging.
5. Use `raise` when an error should be propagated to the caller.
6. Use `with` statements for resource management, such as files, rather than relying on `finally` alone.

Example of resource management:

```
try:    
    with open("data.txt", "r") as file:        
    content = file.read()
except FileNotFoundError:    
    print("File not found")
```

The `with` statement automatically closes the file when the block exits.

## 10. Practice this common interview question

Question: What is the output of the following code, and why?

```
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

A, B, C, D, E

A, C, E

A, C, D, E

A, E

Check answer

### Correct!

Correct answer: A, C, E

- `A` prints before the division.
- The division raises `ZeroDivisionError`, so `B` is skipped.
- The `except` block prints `C`.
- The `else` block is skipped because an exception occurred.
- The `finally` block prints `E`.

Interview tip: Start with the definition, explain the four keywords, give a short code example, and mention specific exceptions and best practices. This demonstrates both conceptual understanding and practical Python knowledge.