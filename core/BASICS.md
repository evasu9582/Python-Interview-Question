# Python Interview Questions: Scope, pip, PEP, and Copying

Here are interview-ready explanations with simple examples for all four topics.

## 1. What is scope in Python?

Interview answer:

Scope defines the region of a program where a variable or name can be accessed. Python uses the LEGB rule to search for names: Local, Enclosing, Global, and Built-in.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1



### The four types of scope

| Scope     | Meaning                                                   |
| --------- | --------------------------------------------------------- |
| Local     | Defined inside a function                                 |
| Enclosing | Defined in an outer function containing a nested function |
| Global    | Defined at module level                                   |
| Built-in  | Names provided by Python, such as `print()` and `len()`   |

Example:

```
x = "global"
def outer():    
    x = "enclosing"    
def inner():        
    x = "local"        
    print(x)    i
inner()
outer()
```

Output:

```
local
```

Python finds `x` in the local scope first, so it prints `"local"`.

Another example using `global`:

```
count = 10
def update():    
    global count    
    count = 20
update()
print(count)
```

Output: `20`

The `global` keyword allows the function to reassign the module-level variable.

Interview tip: Remember LEGB: Local → Enclosing → Global → Built-in.

## 2. What is pip in Python?

Interview answer:

`pip` is Python's package installer. It allows us to install, upgrade, and uninstall third-party Python packages from package indexes such as the Python Package Index (PyPI).

For example, if we need the `requests` library to make HTTP requests, we can install it using pip.

Common commands:

```
# Install a package
python -m pip install requests

# Upgrade a package
python -m pip install --upgrade requests

# Uninstall a package
python -m pip uninstall requests

# Show installed packages
python -m pip list

# Display package details
python -m pip show requests
```

Why do we use pip?

- To install external libraries.
- To manage package versions.
- To install dependencies required by a project.
- To make third-party functionality available without implementing everything ourselves.

Interview tip: pip is the package installer; PyPI is a package repository where many Python packages are published.

## 3. What is PEP in Python?

Interview answer:

PEP stands for Python Enhancement Proposal. It is a document that describes proposed changes, features, standards, or guidelines for the Python language and ecosystem.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://peps.python.org\&sz=32)

Python Enhancement Proposals (PEPs)



### Important PEPs for interviews

| PEP     | Purpose                                             |
| ------- | --------------------------------------------------- |
| PEP 8   | Python coding style guidelines                      |
| PEP 20  | The Zen of Python                                   |
| PEP 257 | Docstring conventions                               |
| PEP 484 | Type hints                                          |
| PEP 572 | Assignment expressions, including the `:=` operator |

### Example: PEP 8

PEP 8 recommends using four spaces per indentation level.

```
# Recommended style
def calculate_total(price, quantity):    
    return price * quantity
```

PEP 8 also recommends readable variable and function names, such as `total_price` and `calculate_total()`.

Why is PEP important?

- It encourages consistent coding standards.
- It documents proposed language improvements.
- It helps developers understand Python conventions.
- It improves code readability and maintainability.

Interview tip: PEP 8 is particularly important because interviewers frequently ask about Python coding standards.

## 4. What is the difference between shallow copy and deep copy?

Interview answer:

A shallow copy creates a new outer object but keeps references to the original object's nested elements. A deep copy creates a new outer object and recursively copies nested objects, subject to the object's copying behavior.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.python.org\&sz=32)

Python 3.15.2 documentation



Python provides the `copy` module for these operations.

### A. Shallow copy

```
import copy
original = [[1, 2], [3, 4]]
shallow = copy.copy(original)
shallow[0][0] = 100
print(original)
print(shallow)
```

Output:

```
[[100, 2], [3, 4]]
[[100, 2], [3, 4]]
```

Why? The outer lists are different objects, but both lists refer to the same nested lists. Changing a nested list through either reference affects the other.

### B. Deep copy

```
import copy
original = [[1, 2], [3, 4]]
deep = copy.deepcopy(original)
deep[0][0] = 100
print(original)
print(deep)
```

Output:

```
[[1, 2], [3, 4]]
[[100, 2], [3, 4]]
```

Why? The nested lists are copied too, so changing the nested list in `deep` does not affect `original`.

### Visual comparison

### Shallow copy

Original list

Shared nested list

Copied list

The outer lists are separate, but nested objects are shared.

### Deep copy

Original

Nested list A

Deep copy

Nested list B

Nested mutable objects are copied independently, where supported.

### Comparison table

| Feature                | Shallow copy      | Deep copy          |
| ---------------------- | ----------------- | ------------------ |
| Outer object           | New object        | New object         |
| Nested mutable objects | Shared references | Recursively copied |
| Copying depth          | One level         | Recursive          |
| Performance            | Generally faster  | Generally slower   |
| Function               | `copy.copy()`     | `copy.deepcopy()`  |

### C. What about normal assignment?

This is a common interview trap.

```
a = [[1, 2], [3, 4]]b = ab[0][0] = 99print(a)
```

Output:

```
[[99, 2], [3, 4]]
```

Here, no copy was created. Both names refer to the same outer list.

Remember:

- `b = a` → same object.
- `copy.copy(a)` → new outer object, shared nested objects.
- `copy.deepcopy(a)` → recursively copies nested objects.

## Final interview revision

Try answering these four questions without looking above.

1. What does LEGB stand for?
2. What is the difference between pip and PyPI?
3. What is the purpose of PEP 8?
4. Why does modifying a nested list in a shallow copy affect the original?

Hide answers

1. Local, Enclosing, Global, Built-in.
2. pip installs packages; PyPI hosts published Python packages.
3. PEP 8 defines Python coding style guidelines.
4. Because the shallow copy and original share references to the nested list.

# Python Interview Questions — Important Concepts

These are common Python interview topics. For each one, focus on the definition, a simple code example, and how to explain it to the interviewer.

## 1. What are pickling and unpickling in Python?

Interview answer:

Pickling is the process of converting a Python object into a byte stream so it can be saved to a file or transmitted.

Unpickling is the reverse process: converting that byte stream back into a Python object.

Python provides the built-in `pickle` module for this.

### Example

```
import pickle
data = {"name": "Vasu", "age": 25}              # Pickling: Python object to byteswith 
open("data.pkl", "wb") as file:    
    pickle.dump(data, file)                     # Unpickling: bytes back to Python objectwith 
open("data.pkl", "rb") as file:    
    loaded_data = pickle.load(file)
print(loaded_data)
```

Output:

```
{'name': 'Vasu', 'age': 25}
```

Important functions:

- `pickle.dump()` — saves a serialized object to a file.
- `pickle.load()` — loads an object from a file.
- `pickle.dumps()` — serializes an object into bytes.
- `pickle.loads()` — deserializes bytes into an object.

Real-world use cases: Saving application state, caching Python objects, and transferring objects between Python processes.

Interview warning: Never unpickle data from an untrusted source. Malicious pickle data can execute arbitrary code.

## 2. What is a decorator in Python?

Interview answer:

A decorator is a function that takes another function or callable, adds or changes its behavior, and returns a callable. It allows us to extend functionality without modifying the original function's code directly.

Decorators are commonly used for logging, authentication, timing, and access control.

### Example

```
def my_decorator(func):    
    def wrapper():        
        print("Before function execution")        
        func()        
        print("After function execution")    
    return wrapper
@my_decorator 
def greet():    
    print("Hello!")
greet()
```

Output:

```
Before function execution
Hello!
After function execution
```

### How does it work?

The syntax:

```
@my_decorator
def greet():    
    print("Hello!")
```

is approximately equivalent to:

```
def greet():    
    print("Hello!")
greet = my_decorator(greet)
```

The decorator wraps the original function with additional behavior.

Interview tip: Mention that `functools.wraps` is commonly used in production decorators to preserve the wrapped function's metadata.

## 3. What is a generator in Python?

Interview answer:

A generator is a special type of iterator that produces values one at a time instead of storing all values in memory at once. In Python, a function containing the `yield` keyword can produce a sequence of values lazily.

Generators are useful when processing large datasets because they can reduce memory usage.

### Example

```
def generate_numbers():    
    yield 1    
    yield 2    
    yield 3
for num in generate_numbers():    
    print(num)
```

Output:

```
1
2
3
```

### Difference between `return` and `yield`

- `return` ends the function and returns a result.
- `yield` produces a value and suspends the generator, allowing it to resume later.

Example:

```
def squares(n):    
    for i in range(n):        
    yield i * i
for value in squares(5):    
    print(value)
```

Output:

```
0
1
4
9
16
```

Interview tip: A generator is lazy: it computes each value when requested rather than creating the entire sequence upfront.

## 4. What are `map()`, `filter()`, and `reduce()`?

These functions are commonly used for functional programming in Python.

### A. `map()`

Interview answer: `map()` applies a function to every item in an iterable and returns an iterator containing the results.

```
numbers = [1, 2, 3, 4] 
result = map(lambda x: x * 2, numbers)
print(list(result))
```

Output:

```
[2, 4, 6, 8]
```

Here, each number is multiplied by two.

### B. `filter()`

Interview answer: `filter()` selects items from an iterable for which a function returns a true value.

```
numbers = [1, 2, 3, 4, 5, 6]
result = filter(lambda x: x % 2 == 0, numbers)
print(list(result))
```

Output:

```
[2, 4, 6]
```

Here, only even numbers are retained.

### C. `reduce()`

Interview answer: `reduce()` repeatedly combines two items using a function until it produces a single accumulated result. It is available in the `functools` module.

```
from functools import reduce
numbers = [1, 2, 3, 4]
result = reduce(lambda x, y: x + y, numbers)
print(result)
```

Output:

```
10
```

The calculation proceeds as follows:

- `1 + 2 = 3`
- `3 + 3 = 6`
- `6 + 4 = 10`

### Quick comparison

| Function   | Purpose                       | Result                   |
| ---------- | ----------------------------- | ------------------------ |
| `map()`    | Transform each item           | Iterator                 |
| `filter()` | Select matching items         | Iterator                 |
| `reduce()` | Combine items into one result | Single accumulated value |

Remember: `map()` transforms, `filter()` selects, and `reduce()` combines.

## 5. What is a lambda function in Python?

Interview answer:

A lambda function is a small anonymous function defined using the `lambda` keyword. It can contain only a single expression and is useful for short operations where defining a regular function would be unnecessary.

### Example

```
# Regular function
def add(a, b):    
    return a + b  # Lambda function

add_lambda = lambda a, b: a + b
print(add(10, 20))
print(add_lambda(10, 20))

```

Output:

```
30
30
```

### Lambda with `sorted()`

```
students = [    ("Ravi", 80),    ("Priya", 95),    ("Amit", 75)]
result = sorted(students, key=lambda student: student[1])
print(result)
```

Output:

```
[('Amit', 75), ('Ravi', 80), ('Priya', 95)]
```

The lambda function tells `sorted()` to sort by the student's marks.

Interview tip: Use lambda functions for short expressions. Use `def` for complex logic because it is easier to read, test, and maintain.

## 6. What is the difference between a list and a tuple?

Interview answer:

A list and a tuple are both ordered Python collections that can store multiple items. The main difference is that lists are mutable, whereas tuples are immutable.

### Example

```
# Listmy_list = [10, 20, 30]
my_list[0] = 100print(my_list)# Tuple
my_tuple = (10, 20, 30)
my_tuple[0] = 100  # Raises TypeErrorprint(my_tuple)
```

Output:

```
[100, 20, 30]
(10, 20, 30)
```

### Comparison table

| Feature                          | List                              | Tuple                                        |
| -------------------------------- | --------------------------------- | -------------------------------------------- |
| Syntax                           | `[1, 2, 3]`                       | `(1, 2, 3)`                                  |
| Mutable                          | Yes                               | No                                           |
| Ordered                          | Yes                               | Yes                                          |
| Allows duplicates                | Yes                               | Yes                                          |
| Can contain different data types | Yes                               | Yes                                          |
| Methods                          | More, e.g. `append()`, `remove()` | Fewer, e.g. `count()`, `index()`             |
| Dictionary key                   | Not hashable                      | Can be hashable if all elements are hashable |
| Typical use                      | Data that changes                 | Data that should remain fixed                |

### When should we use each?

Use a list when data needs to change:

```
shopping_cart = ["milk", "bread"]
shopping_cart.append("eggs")

```

Use a tuple when representing a fixed collection of values:

```
coordinates = (10, 20)
rgb_color = (255, 0, 0)
```

Important interview point: A tuple containing a mutable object can still have that object's contents changed.

```
data = ([1, 2], 3)
data[0].append(4)
print(data)
```

Output:

```
([1, 2, 4], 3)
```

The tuple's elements cannot be reassigned, but the list inside it can be modified.

## Final interview revision

1\. What is pickling?Converting a Python object into a byte stream for storage or transmission. Only unpickle trusted data because pickle can execute code.

2\. What is a decorator?A callable that wraps another callable to add or modify behavior.

3\. What is a generator?An iterator that produces values on demand, commonly using yield.

4\. What does map() do?Applies a function to each item in an iterable.

5\. What does filter() do?Keeps items for which a predicate returns True.

6\. What does reduce() do?Combines iterable items into an accumulated result using a function.

7\. What is a lambda?A small anonymous function containing a single expression.

8\. List vs tuple?

These short answers are useful for quick revision before a Python interview. Practice explaining each concept in your own words, then write the example from memory.