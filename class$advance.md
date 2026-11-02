# Difference between `__init__()` and `__new__()` in Python

Interview answer:

In Python, `__new__()` and `__init__()` are special methods involved in creating and initializing an object.

- `__new__()` is responsible for creating and returning a new object.
- `__init__()` is responsible for initializing the object after it has been created.

## 1. Example

```
class Student:    
    def __new__(cls, name):        
        print("__new__ called")        
        obj = super().__new__(cls)        
        return obj    
    def __init__(self, name):        
        print("__init__ called")        
        self.name = name
student = Student("Ravi")
print(student.name)
```

Output:

```
__new__ called
__init__ called
Ravi
```

How it works:

1. `Student("Ravi")` starts the object creation process.
2. `__new__()` creates and returns the new `Student` object.
3. `__init__()` initializes the returned object by assigning `self.name`.
4. The object is ready to use.

## 2. Key differences

| Feature         | `__new__()`                | `__init__()`                                       |
| --------------- | -------------------------- | -------------------------------------------------- |
| Purpose         | Creates an object          | Initializes an object                              |
| First parameter | `cls` (the class)          | `self` (the instance)                              |
| Return value    | Returns the created object | Must return `None`                                 |
| Called          | Before `__init__()`        | After `__new__()` returns an instance of the class |
| Common use      | Custom object creation     | Setting instance attributes                        |
| Overriding      | Less common                | Very common                                        |

## 3. What happens if `__new__()` does not return an instance of the class?

This is an important interview follow-up.

```
class Demo:    def __new__(cls):        print("Creating object")        return None    def __init__(self):        print("Initializing object")obj = Demo()print(obj)
```

Output:

```
Creating object
None
```

Because `__new__()` returns `None` instead of a `Demo` instance, Python does not call `__init__()`.

## 4. When do we use `__new__()`?

Most of the time, you only need `__init__()`. Override `__new__()` when you need to customize object creation, for example:

- Subclassing immutable types such as `str`, `int`, or `tuple`.
- Controlling instance creation.
- Implementing certain object-creation patterns.

Example with an immutable type:

```
class UpperString(str):    def __new__(cls, value):        return super().__new__(cls, value.upper())text = UpperString("hello")print(text)
```

Output:

```
HELLO
```

Here, `__new__()` is used because strings are immutable; the string value must be established when the object is created.

## 5. Easy way to remember for an interview

`__new__()` = Create

`__init__()` = Initialize

Think of creating a house: `__new__()` constructs the house, while `__init__()` arranges the furniture inside it.

One final detail: `__init__()` initializes an object but does not create or return the object itself. If it explicitly returns a non-`None` value, Python raises a `TypeError`.


# What is a Context Manager in Python?

## 1. Interview answer

A context manager in Python is an object that manages resources by setting them up before a block of code executes and cleaning them up afterward, even if an exception occurs.

Python uses the `with` statement to work with context managers.

Common examples include:

- Opening and closing files.
- Managing database connections and transactions.
- Acquiring and releasing thread locks.
- Managing temporary resources.

## 2. Simple example

Without a context manager:

```
file = open("data.txt", "r")
try:    
    content = file.read()    
    print(content)
finally:    
    file.close()
```

With a context manager:

```
with open("data.txt", "r") as file:    content = file.read()    print(content)
```

Why is the second approach better?

The `with` statement ensures that the file is closed when the block exits, including when an exception occurs. It makes the code cleaner and reduces resource-management errors.

## 3. How does a context manager work internally?

A context manager typically implements two special methods:

- `__enter__()` — runs when entering the `with` block and returns the value assigned after `as`.
- `__exit__()` — runs when leaving the block, including when an exception occurs.

Example:

```
class MyContext:    
    def __enter__(self):        
        print("Entering context")        
        return self    
    def __exit__(self, exc_type, exc_value, traceback):        
        print("Exiting context")
        with MyContext() as obj:    
            print("Inside context")
```

Output:

```
Entering context
Inside context
Exiting context
```

The `exc_type`, `exc_value`, and `traceback` parameters provide exception information when an exception occurs inside the block.

If `__exit__()` returns `True`, it can suppress the exception. If it returns `False` or `None`, the exception normally propagates.

## 4. Creating a context manager using `contextlib`

Python also provides the `contextlib` module, which lets you create context managers using a generator function and the `@contextmanager` decorator.

```
from contextlib import contextmanager
@contextmanager
def my_context():    
    print("Setup")    
    try:        
        yield "Resource"    
    finally:        
        print("Cleanup")
        with my_context() as value:    
            print(value)
```

Output:

```
Setup
Resource
Cleanup
```

Here, code before `yield` performs setup, the yielded value is assigned to `value`, and the `finally` block performs cleanup.

## 5. Common interview follow-up questions

| Question                                                      | Short answer                                                                                     |
| ------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| What is a context manager?                                    | An object that manages setup and cleanup around a block of code.                                 |
| Which keyword is used?                                        | `with`                                                                                           |
| Which methods are required for a class-based context manager? | `__enter__()` and `__exit__()`                                                                   |
| What is `contextlib`?                                         | A module that provides utilities for creating and managing contexts.                             |
| Can a context manager handle exceptions?                      | Yes. Its exit logic runs when an exception occurs, and it can optionally suppress the exception. |
| What is the main advantage?                                   | Reliable resource cleanup and more readable code.                                                |

Best one-line interview answer:

"A context manager is a Python mechanism used with the `with` statement to manage resources safely, ensuring that setup and cleanup operations are handled properly, even if an exception occurs."


### How did you handle authentication in your project?

“In my project, I used JWT authentication with FastAPI to secure REST API endpoints.

When a user logs in, I verify their username and password.

I store passwords in the database in hashed format, not as plain text.

After successful login, I generate a JWT access token.

The client sends this token in the Authorization header with every protected API request.

I use FastAPI's dependency injection to extract and validate the token.

I check the token's signature and expiration time.

If the token is valid, the user can access the protected endpoint.

If the token is invalid or expired, I return a 401 Unauthorized response.

I also use role-based authorization to restrict access to certain endpoints when required.

This approach helps secure the REST API without maintaining server-side login sessions.”

### Simple follow-up questions

1\. What is JWT?\
JWT is a token used to securely authenticate users.

2\. Why did you use JWT?\
It is suitable for REST APIs and supports stateless authentication.

3\. What is authentication?\
Authentication verifies the identity of a user.

4\. What is authorization?\
Authorization checks what resources a user can access.

5\. What happens when a token expires?\
The API rejects the token and returns 401 Unauthorized.

6\. How do you protect passwords?\
I store passwords using secure hashing, such as Argon2.

7\. What is a Bearer token?\
It is a token sent in the Authorization header.

8\. What is the difference between 401 and 403?\
401 means authentication failed. 403 means the user does not have permission.