# Python Interview Questions: Core Concepts

This guide covers common Python interview topics with concise explanations,
examples, and quick revision questions.

## 1. Scope in Python

Scope is the region where a name can be accessed. Python looks up a name using
the **LEGB** order:

| Scope | Meaning |
| --- | --- |
| Local | Defined inside the current function |
| Enclosing | Defined in an outer function containing the current function |
| Global | Defined at the module level |
| Built-in | Provided by Python, such as `print()` and `len()` |

### Example: local and enclosing scopes

```python
x = "global"


def outer():
    x = "enclosing"

    def inner():
        x = "local"
        print(x)

    inner()


outer()
```

Output:

```text
local
```

Python finds `x` in the local scope first.

### Reassigning a global name

```python
count = 10


def update():
    global count
    count = 20


update()
print(count)
```

Output:

```text
20
```

The `global` keyword allows a function to reassign a module-level name.

> **Interview tip:** Remember LEGB: Local → Enclosing → Global → Built-in.

## 2. `pip` in Python

`pip` is Python's package installer. It installs, upgrades, and uninstalls
third-party packages, often from the Python Package Index (PyPI).

```console
# Install a package
python -m pip install requests

# Upgrade a package
python -m pip install --upgrade requests

# Uninstall a package
python -m pip uninstall requests

# List installed packages
python -m pip list

# Show package details
python -m pip show requests
```

We use `pip` to install external libraries, manage package versions, and install
project dependencies.

> **Interview tip:** `pip` installs packages; PyPI is a repository where Python
> packages are published.

## 3. PEPs in Python

PEP stands for **Python Enhancement Proposal**. A PEP documents a proposal,
standard, or guideline for the Python language and ecosystem.

| PEP | Purpose |
| --- | --- |
| PEP 8 | Python style guidelines |
| PEP 20 | The Zen of Python |
| PEP 257 | Docstring conventions |
| PEP 484 | Type hints |
| PEP 572 | Assignment expressions, including the `:=` operator |

### Example: PEP 8

PEP 8 recommends using four spaces per indentation level and choosing readable
names.

```python
def calculate_total(price, quantity):
    return price * quantity
```

PEPs help document Python conventions and proposals and encourage consistent,
maintainable code.

> **Interview tip:** PEP 8 is the style guide commonly referenced in Python
> interviews.

## 4. Shallow copy and deep copy

A **shallow copy** creates a new outer object but keeps references to nested
objects. A **deep copy** recursively copies nested objects, subject to each
object's copying behavior.

Python provides these operations in the `copy` module.

### Shallow copy

```python
import copy

original = [[1, 2], [3, 4]]
shallow = copy.copy(original)
shallow[0][0] = 100

print(original)
print(shallow)
```

Output:

```text
[[100, 2], [3, 4]]
[[100, 2], [3, 4]]
```

The outer lists are different objects, but they refer to the same nested lists.

### Deep copy

```python
import copy

original = [[1, 2], [3, 4]]
deep = copy.deepcopy(original)
deep[0][0] = 100

print(original)
print(deep)
```

Output:

```text
[[1, 2], [3, 4]]
[[100, 2], [3, 4]]
```

The nested lists are copied too, so changing one does not affect the other.

### Assignment is not copying

```python
a = [[1, 2], [3, 4]]
b = a
b[0][0] = 99
print(a)
```

Output:

```text
[[99, 2], [3, 4]]
```

Both names refer to the same outer list.

| Expression | Result |
| --- | --- |
| `b = a` | Same object |
| `copy.copy(a)` | New outer object; nested objects are shared |
| `copy.deepcopy(a)` | Nested objects are recursively copied |

## 5. Pickling and unpickling

**Pickling** converts a Python object into a byte stream so it can be saved or
transmitted. **Unpickling** converts that byte stream back into a Python
object. Python provides the `pickle` module for this.

```python
import pickle

data = {"name": "Vasu", "age": 25}

with open("data.pkl", "wb") as file:
    pickle.dump(data, file)

with open("data.pkl", "rb") as file:
    loaded_data = pickle.load(file)

print(loaded_data)
```

Output:

```text
{'name': 'Vasu', 'age': 25}
```

Common functions:

- `pickle.dump()` writes an object to a file.
- `pickle.load()` reads an object from a file.
- `pickle.dumps()` serializes an object to bytes.
- `pickle.loads()` deserializes bytes to an object.

Typical uses include saving application state, caching Python objects, and
transferring objects between Python processes.

> **Security warning:** Only unpickle data from trusted sources. Malicious
> pickle data can execute arbitrary code.

## 6. Decorators

A decorator is a callable that takes another callable, adds or changes its
behavior, and returns a callable. Decorators are often used for logging,
authentication, timing, and access control.

```python
from functools import wraps


def my_decorator(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        print("Before function execution")
        result = func(*args, **kwargs)
        print("After function execution")
        return result

    return wrapper


@my_decorator
def greet():
    print("Hello!")


greet()
```

Output:

```text
Before function execution
Hello!
After function execution
```

The decorator syntax:

```python
@my_decorator
def greet():
    print("Hello!")
```

is equivalent to:

```python
def greet():
    print("Hello!")


greet = my_decorator(greet)
```

`functools.wraps` preserves metadata from the wrapped function.

## 7. Generators

A generator produces values one at a time instead of storing the entire
sequence in memory. A function containing `yield` produces values lazily.

```python
def generate_numbers():
    yield 1
    yield 2
    yield 3


for number in generate_numbers():
    print(number)
```

Output:

```text
1
2
3
```

### `return` and `yield`

- `return` ends a function and returns a result.
- `yield` produces a value and suspends the generator so it can resume later.

```python
def squares(n):
    for number in range(n):
        yield number * number


for value in squares(5):
    print(value)
```

Output:

```text
0
1
4
9
16
```

Generators are useful when processing large sequences because values are
computed as needed.

## 8. `map()`, `filter()`, and `reduce()`

These functions process items in an iterable.

### `map()`

`map()` applies a function to each item and returns an iterator.

```python
numbers = [1, 2, 3, 4]
result = map(lambda number: number * 2, numbers)
print(list(result))
```

Output:

```text
[2, 4, 6, 8]
```

### `filter()`

`filter()` keeps items for which a function returns a true value.

```python
numbers = [1, 2, 3, 4, 5, 6]
result = filter(lambda number: number % 2 == 0, numbers)
print(list(result))
```

Output:

```text
[2, 4, 6]
```

### `reduce()`

`reduce()` repeatedly combines items into one accumulated result. It is
available from `functools`.

```python
from functools import reduce

numbers = [1, 2, 3, 4]
result = reduce(lambda left, right: left + right, numbers)
print(result)
```

Output:

```text
10
```

The calculation is `1 + 2 = 3`, then `3 + 3 = 6`, then `6 + 4 = 10`.

| Function | Purpose | Result |
| --- | --- | --- |
| `map()` | Transform each item | Iterator |
| `filter()` | Select matching items | Iterator |
| `reduce()` | Combine items | One accumulated value |

> **Remember:** `map()` transforms, `filter()` selects, and `reduce()` combines.

## 9. Lambda functions

A lambda is a small anonymous function defined with the `lambda` keyword. It
contains a single expression and is useful for short operations.

```python
def add(a, b):
    return a + b


add_lambda = lambda a, b: a + b
print(add(10, 20))
print(add_lambda(10, 20))
```

Output:

```text
30
30
```

### Lambda with `sorted()`

```python
students = [("Ravi", 80), ("Priya", 95), ("Amit", 75)]
result = sorted(students, key=lambda student: student[1])
print(result)
```

Output:

```text
[('Amit', 75), ('Ravi', 80), ('Priya', 95)]
```

The lambda tells `sorted()` to sort by each student's mark. Use `def` for
complex logic because named functions are easier to read, test, and maintain.

## 10. Lists and tuples

Lists and tuples are ordered collections that can hold multiple items. Lists
are mutable; tuples are immutable.

```python
my_list = [10, 20, 30]
my_list[0] = 100
print(my_list)

my_tuple = (10, 20, 30)
print(my_tuple)
```

Output:

```text
[100, 20, 30]
(10, 20, 30)
```

Changing an item in a tuple raises `TypeError`:

```python
my_tuple = (10, 20, 30)
my_tuple[0] = 100  # Raises TypeError
```

| Feature | List | Tuple |
| --- | --- | --- |
| Syntax | `[1, 2, 3]` | `(1, 2, 3)` |
| Mutable | Yes | No |
| Ordered; allows duplicates | Yes | Yes |
| Methods | More, such as `append()` and `remove()` | Fewer, such as `count()` and `index()` |
| Usual purpose | Data that changes | Data that should remain fixed |
| Dictionary key | Not hashable | Hashable if all elements are hashable |

Use a list when the collection needs to change:

```python
shopping_cart = ["milk", "bread"]
shopping_cart.append("eggs")
```

Use a tuple for a fixed collection of values:

```python
coordinates = (10, 20)
rgb_color = (255, 0, 0)
```

A tuple cannot have its items reassigned, but it can contain a mutable object
whose contents can change:

```python
data = ([1, 2], 3)
data[0].append(4)
print(data)
```

Output:

```text
([1, 2, 4], 3)
```

## Quick revision

1. **What does LEGB stand for?** Local, Enclosing, Global, Built-in.
2. **What is the difference between `pip` and PyPI?** `pip` installs
   packages; PyPI hosts published packages.
3. **What is PEP 8?** Python's style guide.
4. **Why can a shallow copy affect the original?** Both share references to
   nested objects.
5. **What is pickling?** Converting a Python object to bytes for storage or
   transmission. Only unpickle trusted data.
6. **What is a decorator?** A callable that wraps another callable to add or
   change behavior.
7. **What is a generator?** An iterator that produces values on demand, often
   using `yield`.
8. **What do `map()`, `filter()`, and `reduce()` do?** Transform, select, and
   combine iterable items, respectively.
9. **What is a lambda?** A small anonymous function containing one expression.
10. **What is the difference between a list and a tuple?** A list is mutable;
    a tuple is immutable.

Practice explaining each concept in your own words, then write the examples
from memory.
