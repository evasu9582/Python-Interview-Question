# Advanced Python Interview Questions

## 1. `__new__()` vs. `__init__()`

Both methods participate in object creation:

- `__new__()` creates and returns an object.
- `__init__()` initializes an object after it has been created.

### Example

```python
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

```text
__new__ called
__init__ called
Ravi
```

The sequence is:

1. `Student("Ravi")` begins object creation.
2. `__new__()` creates and returns a `Student` instance.
3. Python calls `__init__()` to initialize that instance.
4. The initialized object is ready to use.

| Feature | `__new__()` | `__init__()` |
| --- | --- | --- |
| Purpose | Creates an object | Initializes an object |
| First parameter | `cls` (the class) | `self` (the instance) |
| Return value | Returns the object | Must return `None` |
| Called | Before initialization | After `__new__()` returns an instance of the class |
| Common use | Custom object creation | Setting instance attributes |
| How often it is overridden | Less commonly | Commonly |

### What if `__new__()` does not return an instance of the class?

If `__new__()` returns an object that is not an instance of the class, Python
does not call that class's `__init__()`.

```python
class Demo:
    def __new__(cls):
        print("Creating object")
        return None

    def __init__(self):
        print("Initializing object")


obj = Demo()
print(obj)
```

Output:

```text
Creating object
None
```

### When should `__new__()` be overridden?

Most classes only need `__init__()`. Overriding `__new__()` can be useful when:

- Subclassing immutable types such as `str`, `int`, or `tuple`.
- Controlling how instances are created.
- Implementing certain object-creation patterns.

For example, an immutable string's value must be set during object creation:

```python
class UpperString(str):
    def __new__(cls, value):
        return super().__new__(cls, value.upper())


text = UpperString("hello")
print(text)
```

Output:

```text
HELLO
```

> **Easy way to remember:** `__new__()` creates; `__init__()` initializes.
> `__init__()` does not create or return the object. If it explicitly returns
> a non-`None` value, Python raises `TypeError`.

## 2. Context managers

A context manager manages setup and cleanup around a block of code. The `with`
statement uses context managers to help ensure cleanup happens even if an
exception occurs.

Common uses include:

- Opening and closing files.
- Managing database connections and transactions.
- Acquiring and releasing thread locks.
- Managing temporary resources.

### Managing a file

Without a context manager:

```python
file = open("data.txt", "r")
try:
    content = file.read()
    print(content)
finally:
    file.close()
```

With a context manager:

```python
with open("data.txt", "r") as file:
    content = file.read()
    print(content)
```

The `with` statement closes the file when the block exits, including when an
exception occurs.

### How does a class-based context manager work?

A class-based context manager typically implements:

- `__enter__()` — runs when entering the `with` block and returns the value
  bound after `as`.
- `__exit__()` — runs when leaving the block, including when an exception
  occurs.

```python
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

```text
Entering context
Inside context
Exiting context
```

The `exc_type`, `exc_value`, and `traceback` parameters describe an exception
raised inside the `with` block. If `__exit__()` returns a truthy value, the
exception is suppressed. If it returns a false value or `None`, the exception
continues to propagate.

### Creating a context manager with `contextlib`

The `contextlib` module provides the `@contextmanager` decorator for writing a
context manager as a generator. Code before `yield` performs setup; code after
`yield` performs cleanup.

```python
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

```text
Setup
Resource
Cleanup
```

### Context-manager quick review

| Question | Short answer |
| --- | --- |
| What is a context manager? | An object that manages setup and cleanup around a block of code. |
| Which keyword is used? | `with` |
| Which methods does a class-based context manager implement? | `__enter__()` and `__exit__()` |
| What is `contextlib`? | A module with utilities for creating and managing contexts. |
| Can a context manager handle exceptions? | Yes. Its exit logic runs when an exception occurs and can optionally suppress it. |
| What is the main advantage? | Reliable resource cleanup and more readable code. |

> **One-line answer:** A context manager works with the `with` statement to
> manage resources safely and ensure cleanup, even if an exception occurs.

## 3. Project interview question: Authentication

### How did you handle authentication in your project?

> In my project, I used JWT authentication with FastAPI to secure REST API
> endpoints.
>
> When a user logs in, I verify their username and password. Passwords are
> stored in the database as hashes, not in plain text. After a successful
> login, I generate a JWT access token.
>
> The client sends the token in the `Authorization` header with each request
> to a protected endpoint. FastAPI dependency injection extracts and validates
> the token, including its signature and expiration time. If the token is
> valid, the request can proceed; if it is invalid or expired, the API returns
> `401 Unauthorized`.
>
> When required, I also use role-based authorization to restrict access to
> specific endpoints. This allows the REST API to authenticate requests
> without maintaining server-side login sessions.

### Common follow-up questions

1. **What is JWT?** A token format commonly used to carry claims between
   parties.
2. **Why did you use JWT?** It is suitable for REST APIs and supports
   stateless authentication.
3. **What is authentication?** Verifying a user's identity.
4. **What is authorization?** Determining what an authenticated user can
   access.
5. **What happens when a token expires?** The API rejects it; the client may
   need to authenticate again or use a refresh-token flow if the application
   supports one.
6. **How do you protect passwords?** Store them using a suitable password
   hashing algorithm, such as Argon2.
7. **What is a Bearer token?** A token sent in the `Authorization` header
   using the `Bearer` scheme.
8. **What is the difference between `401` and `403`?** `401` means valid
   authentication is missing or failed; `403` means the request is understood
   but the user is not permitted to access the resource.
