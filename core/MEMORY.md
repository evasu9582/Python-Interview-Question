# Python Memory Management: Interview Guide

## 1. What is memory management in Python?

Memory management is the process of allocating, using, and freeing memory for
objects while a program runs. Python manages most of this automatically, so
developers generally do not allocate or free object memory manually.

In CPython, memory management involves:

- A private heap for Python objects and related data.
- A memory allocator that manages memory requests.
- Reference counting to track references to objects.
- A cyclic garbage collector to detect certain unreachable reference cycles.

For example:

```python
x = [10, 20, 30]
y = x
del x
```

Both names initially refer to the same list. Deleting `x` removes that name,
but the list remains available through `y`.

> **Interview point:** Deleting a variable does not necessarily delete the
> object it referred to.

## 2. What are the main components of memory management?

### Private heap

Python objects and data structures are stored in a private heap managed by
Python's memory manager. Developers normally do not manage this heap directly.

### Reference counting

CPython tracks references to objects. When an object's reference count reaches
zero, it can generally be deallocated.

### Garbage collection

Reference counting alone cannot reclaim objects that refer to each other in a
cycle. Python's cyclic garbage collector can detect and reclaim some
unreachable cycles.

## 3. What is reference counting?

Reference counting tracks how many references point to an object. In CPython,
an object can generally be deallocated when its reference count reaches zero.

```python
import sys

a = [1, 2, 3]
b = a
print(sys.getrefcount(a))

del b
print(sys.getrefcount(a))
```

The second count is generally lower than the first. `sys.getrefcount()` creates
a temporary reference to its argument, so the displayed count includes that
extra reference. Exact counts can vary with the Python implementation and
context.

`del b` removes the name `b`; it does not necessarily destroy the list.

## 4. What is garbage collection?

Garbage collection reclaims memory occupied by objects that are no longer
reachable. CPython's reference counting handles many objects, while the
cyclic garbage collector can handle unreachable reference cycles. The `gc`
module provides tools for working with cyclic garbage collection.

Example of a reference cycle:

```python
import gc


class Node:
    pass


a = Node()
b = Node()
a.other = b
b.other = a

del a
del b
collected = gc.collect()
print("Unreachable objects collected:", collected)
```

The two nodes refer to each other. After the external names are deleted, the
objects are no longer reachable from the rest of the program and can be
collected.

`gc.collect()` requests garbage collection; it does not mean every object in
memory will be freed.

## 5. What happens when we use `del`?

The `del` statement removes a reference, such as a variable name or a list
element. If that was the last reference to an object, CPython can usually
deallocate it. Otherwise, the object remains available through its other
references.

```python
x = [10, 20, 30]
y = x
del x
print(y)
```

Output:

```text
[10, 20, 30]
```

The list remains accessible through `y`.

## 6. Does Python return freed memory to the operating system immediately?

Not necessarily. Python may retain freed memory in its internal allocators so
it can reuse that memory for future objects. Therefore, deallocating an object
does not guarantee that the process's reported memory usage immediately
decreases.

## 7. How can we improve memory usage?

- Use generators to process large sequences incrementally.
- Avoid keeping unnecessary references to large objects.
- Use `with` statements to manage files and other supported resources.
- Profile memory usage with tools such as `tracemalloc`.
- Use `gc` to inspect or collect reference cycles when appropriate.
- Avoid unnecessary copies of large lists, dictionaries, or data frames.

For example, a list comprehension creates the entire list:

```python
numbers = [number * number for number in range(1_000_000)]
```

A generator expression produces values on demand:

```python
numbers = (number * number for number in range(1_000_000))
```

The generator generally uses less memory when values are consumed
incrementally, because it does not store the entire result list.

## 8. Quick interview revision

| Question | Key answer |
| --- | --- |
| Who manages Python memory? | Python's memory manager |
| Where are Python objects stored in CPython? | In a private heap |
| What is reference counting? | Tracking references to an object |
| What does the cyclic garbage collector do? | Finds some unreachable reference cycles |
| What does `del` do? | Removes a reference or binding |
| What does `gc.collect()` do? | Requests garbage collection |
| Is freed memory always returned to the OS? | No; it may be retained for reuse |

### A 30-second interview answer

> Python manages memory automatically through its memory manager. In CPython,
> objects are allocated in a private heap. Reference counting tracks references
> and allows objects with zero references to be deallocated. A cyclic garbage
> collector can reclaim unreachable reference cycles. We can improve memory
> efficiency by avoiding unnecessary references, using generators for large
> datasets, and profiling memory usage when needed.
