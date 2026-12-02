# NumPy Interview Questions and Answers

Prepare for a NumPy interview with concise explanations, examples, outputs, and coding questions.

## Contents

- [1. NumPy Fundamentals](#1-numpy-fundamentals)
- [2. NumPy Array Manipulation](#2-numpy-array-manipulation)
- [3. NumPy Mathematical and Statistical Operations](#3-numpy-mathematical-and-statistical-operations)
- [4. Important NumPy Coding Interview Programs](#4-important-numpy-coding-interview-programs)
- [5. Advanced NumPy Questions](#5-advanced-numpy-questions)
- [6. Practical Interview Preparation Priority](#6-practical-interview-preparation-priority)
- [7. NumPy Mock Interview](#7-numpy-mock-interview)

## 1. NumPy Fundamentals

#### 1. What is NumPy?

NumPy stands for Numerical Python. It is a Python library used for numerical computations, mathematical operations, and working with multidimensional arrays.

It is faster than Python lists because it uses optimized, homogeneous data structures.

#### 2. What is an ndarray in NumPy?

An ndarray is an N-dimensional array used to store elements of the same data type.

Example:

```python
import numpy as np

arr = np.array([10, 20, 30, 40])

print(arr)
print(type(arr))
```

Output:

```text
[10 20 30 40]
<class 'numpy.ndarray'>
```

#### 3. What is the difference between a Python list and a NumPy array?

| Python List                                   | NumPy Array                                     |
| --------------------------------------------- | ----------------------------------------------- |
| Can store different data types                | Generally stores elements of the same data type |
| Slower for numerical operations               | Faster for numerical operations                 |
| Does not support direct vectorized operations | Supports vectorized operations                  |
| Uses more memory for numerical data           | Generally memory efficient                      |

#### 4. How do you create a NumPy array?

```python
import numpy as np

a = np.array([1, 2, 3])
b = np.array([[1, 2], [3, 4]])

print(a)
print(b)
```

#### 5. What are the different ways to create NumPy arrays?

```python
import numpy as np

np.array([1, 2, 3])
np.zeros((2, 3))
np.ones((2, 3))
np.empty((2, 3))
np.arange(1, 10)
np.linspace(1, 10, 5)
np.eye(3)
```

#### 6. What is the difference between arange() and linspace()?

- `arange()` generates values using a specified step size.
- `linspace()` generates a specified number of equally spaced values.

```python
np.arange(1, 10, 2)
# [1 3 5 7 9]

np.linspace(1, 10, 5)
# [1.   3.25 5.5  7.75 10.]
```

#### 7. What are the important attributes of a NumPy array?

```python
arr = np.array([[1, 2, 3], [4, 5, 6]])

print(arr.ndim)    # Number of dimensions
print(arr.shape)   # (2, 3)
print(arr.size)    # 6
print(arr.dtype)   # Data type
print(arr.itemsize) # Size of each element in bytes
```

#### 8. What is the difference between shape, size and ndim?

- `shape`: Returns the number of rows and columns.
- `size`: Returns the total number of elements.
- `ndim`: Returns the number of dimensions.

#### 9. How do you check the data type of an array?

```python
arr = np.array([10, 20, 30])

print(arr.dtype)
```

#### 10. How do you convert the data type of a NumPy array?

Using `astype()`.

```python
arr = np.array([1, 2, 3])

new_arr = arr.astype(float)

print(new_arr)
```

## 2. NumPy Array Manipulation

#### 11. What is reshaping in NumPy?

Reshaping changes the dimensions of an array without changing its data.

```python
arr = np.array([1, 2, 3, 4, 5, 6])

new_arr = arr.reshape(2, 3)

print(new_arr)
```

Output:

```text
[[1 2 3]
 [4 5 6]]
```

#### 12. What is the difference between reshape() and resize()?

- `reshape()` returns an array with a new shape without changing the original array's shape.
- `resize()` changes the shape of the array in place when used as an array method.

#### 13. What is flatten() in NumPy?

It converts a multidimensional array into a one-dimensional array and returns a copy.

```python
arr = np.array([[1, 2], [3, 4]])

print(arr.flatten())
```

Output:

```text
[1 2 3 4]
```

#### 14. What is the difference between flatten() and ravel()?

- `flatten()` always returns a copy.
- `ravel()` returns a view whenever possible; otherwise, it returns a copy.

#### 15. How do you transpose a NumPy array?

Transpose converts rows into columns and columns into rows.

```python
arr = np.array([[1, 2, 3], [4, 5, 6]])

print(arr.T)
```

Output:

```text
[[1 4]
 [2 5]
 [3 6]]
```

#### 16. What is array slicing?

Array slicing is used to extract a specific portion of an array.

```python
arr = np.array([10, 20, 30, 40, 50])

print(arr[1:4])
```

Output:

```text
[20 30 40]
```

#### 17. How do you access elements in a 2D array?

```python
arr = np.array([[10, 20, 30],
                [40, 50, 60]])

print(arr[0, 1])  # 20
print(arr[1, 2])  # 60
```

#### 18. How do you combine two NumPy arrays?

Using `concatenate()`.

```python
a = np.array([1, 2, 3])
b = np.array([4, 5, 6])

result = np.concatenate((a, b))

print(result)
```

#### 19. What is the difference between vstack() and hstack()?

- `vstack()` combines arrays vertically (row-wise).
- `hstack()` combines arrays horizontally (column-wise).

```python
a = np.array([1, 2])
b = np.array([3, 4])

print(np.vstack((a, b)))
print(np.hstack((a, b)))
```

#### 20. What is broadcasting in NumPy?

Broadcasting allows NumPy to perform operations between arrays of different shapes when their dimensions are compatible.

```python
arr = np.array([10, 20, 30])

print(arr + 5)
```

Output:

```text
[15 25 35]
```

## 3. NumPy Mathematical and Statistical Operations

#### 21. How do you perform mathematical operations on NumPy arrays?

```python
a = np.array([10, 20, 30])
b = np.array([1, 2, 3])

print(a + b)
print(a - b)
print(a * b)
print(a / b)
```

#### 22. What is vectorization in NumPy?

Vectorization means performing operations on entire arrays without writing explicit Python loops.

```python
arr = np.array([1, 2, 3, 4])

result = arr * 2

print(result)
```

#### 23. How do you calculate the mean, median and standard deviation?

```python
arr = np.array([10, 20, 30, 40, 50])

print(np.mean(arr))
print(np.median(arr))
print(np.std(arr))
```

#### 24. How do you find the minimum and maximum values?

```python
arr = np.array([10, 50, 20, 80, 30])

print(np.min(arr))
print(np.max(arr))
```

#### 25. What is axis in NumPy?

The axis parameter specifies the direction in which an operation is performed.

For a 2D array:

- `axis=0`: Performs operations column-wise.
- `axis=1`: Performs operations row-wise.

```python
arr = np.array([[10, 20, 30],
                [40, 50, 60]])

print(np.sum(arr, axis=0))
# [50 70 90]

print(np.sum(arr, axis=1))
# [60 150]
```

#### 26. How do you find unique elements in an array?

```python
arr = np.array([10, 20, 10, 30, 20, 40])

print(np.unique(arr))
```

Output:

```text
[10 20 30 40]
```

#### 27. How do you sort a NumPy array?

```python
arr = np.array([40, 10, 30, 20])

print(np.sort(arr))
```

#### 28. How do you find the index of the maximum and minimum values?

```python
arr = np.array([10, 50, 20, 80, 30])

print(np.argmax(arr))
print(np.argmin(arr))
```

Output:

```text
3
0
```

#### 29. What is the difference between sum() and cumsum()?

- `sum()` returns the total sum.
- `cumsum()` returns the cumulative sum.

```python
arr = np.array([1, 2, 3, 4])

print(np.sum(arr))
# 10

print(np.cumsum(arr))
# [1 3 6 10]
```

#### 30. How do you generate random numbers using NumPy?

```python
import numpy as np

print(np.random.rand(3))
print(np.random.randint(1, 100, size=5))
print(np.random.randn(3))
```

## 4. Important NumPy Coding Interview Programs

These are particularly useful for practical coding rounds.

#### 31. Find the second-largest element in a NumPy array.

```python
import numpy as np

arr = np.array([10, 50, 30, 80, 80, 20])

unique_arr = np.unique(arr)

print(unique_arr[-2])
```

Output:

```text
50
```

#### 32. Find even and odd numbers in an array.

```python
arr = np.array([1, 2, 3, 4, 5, 6])

even = arr[arr % 2 == 0]
odd = arr[arr % 2 != 0]

print("Even:", even)
print("Odd:", odd)
```

#### 33. Replace all negative numbers with zero.

```python
arr = np.array([10, -20, 30, -40, 50])

arr[arr < 0] = 0

print(arr)
```

Output:

```text
[10  0 30  0 50]
```

#### 34. Find common elements between two arrays.

```python
a = np.array([1, 2, 3, 4])
b = np.array([3, 4, 5, 6])

print(np.intersect1d(a, b))
```

Output:

```text
[3 4]
```

#### 35. Find the elements that are greater than 25.

```python
arr = np.array([10, 20, 30, 40, 50])

result = arr[arr > 25]

print(result)
```

Output:

```text
[30 40 50]
```

#### 36. Reverse a NumPy array.

```python
arr = np.array([10, 20, 30, 40, 50])

print(arr[::-1])
```

#### 37. Find duplicate elements in a NumPy array.

```python
arr = np.array([10, 20, 30, 20, 40, 10])

unique, counts = np.unique(arr, return_counts=True)

duplicates = unique[counts > 1]

print(duplicates)
```

Output:

```text
[10 20]
```

#### 38. Multiply two matrices using NumPy.

```python
a = np.array([[1, 2],
              [3, 4]])

b = np.array([[5, 6],
              [7, 8]])

result = np.dot(a, b)

print(result)
```

#### 39. Find the diagonal elements of a matrix.

```python
arr = np.array([[1, 2, 3],
                [4, 5, 6],
                [7, 8, 9]])

print(np.diag(arr))
```

Output:

```text
[1 5 9]
```

#### 40. Find the sum of each row and column in a matrix.

```python
arr = np.array([[1, 2, 3],
                [4, 5, 6],
                [7, 8, 9]])

print("Row sum:", np.sum(arr, axis=1))
print("Column sum:", np.sum(arr, axis=0))
```

## 5. Advanced NumPy Questions

These questions can help you prepare for slightly more technical interview rounds.

| Question                                    | Simple answer                                                                 |
| ------------------------------------------- | ----------------------------------------------------------------------------- |
| What is broadcasting?                       | Performing operations between compatible array shapes.                        |
| What is vectorization?                      | Performing operations on arrays without explicit loops.                       |
| What is Boolean indexing?                   | Filtering elements using True/False conditions.                               |
| What is fancy indexing?                     | Accessing array elements using lists or arrays of indices.                    |
| What is a view?                             | A new array object that shares data with the original array.                  |
| What is a copy?                             | An independent array with separate data.                                      |
| What is the difference between `*` and `@`? | `*` performs element-wise multiplication; `@` performs matrix multiplication. |
| What is `np.where()`?                       | Selects values based on a condition.                                          |
| What is `np.any()`?                         | Returns True if at least one element satisfies a condition.                   |
| What is `np.all()`?                         | Returns True if all elements satisfy a condition.                             |

Example of `np.where()`:

```python
arr = np.array([10, 20, 30, 40])

result = np.where(arr > 20, 1, 0)

print(result)
```

Output:

```text
[0 0 1 1]
```

## 6. Practical Interview Preparation Priority

Prepare these topics in the following order:

### Priority 1 — Must Prepare

**High priority**

- Array creation and attributes
- Array indexing and slicing
- Reshape, flatten and transpose
- Broadcasting
- Axis 0 vs Axis 1
- Mathematical and statistical functions

### Priority 2 — Coding Round

**Important**

- Find second-largest element
- Find duplicates
- Filter even and odd numbers
- Sort arrays
- Matrix multiplication
- Find common elements

### Priority 3 — Advanced

**Additional preparation**

- Broadcasting rules
- Vectorization
- Views vs copies
- Random number generation
- Boolean and fancy indexing

## 7. NumPy Mock Interview

Use this as a one-question practice prompt:

Question 1 of 5

Fundamentals

**What is NumPy, and why is it faster than Python lists?**

**My suggestion:** Practise questions 1–30, then complete coding questions 31–40. Focus on `axis`, broadcasting, slicing, reshaping, and vectorization.

Good luck with your interview!