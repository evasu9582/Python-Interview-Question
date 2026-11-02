# Multiprocessing in Python — Interview Explanation

## 1. What is multiprocessing in Python?

Interview answer:

Multiprocessing in Python is a technique that allows us to run multiple processes simultaneously. Each process has its own Python interpreter and memory space, and processes can execute tasks independently.

Python provides the built-in `multiprocessing` module to create and manage processes.

The main advantage of multiprocessing is that it can achieve true parallel execution of CPU-bound tasks by using multiple CPU cores.

For example, multiprocessing is useful for:

- Large mathematical calculations
- Image and video processing
- Data processing and transformation
- Scientific computing
- Running independent CPU-intensive tasks in parallel

## 2. Difference between multiprocessing and multithreading

This is one of the most common Python interview questions.

| Feature                | Multiprocessing                   | Multithreading                                                    |
| ---------------------- | --------------------------------- | ----------------------------------------------------------------- |
| Execution              | Separate processes                | Multiple threads within a process                                 |
| Memory                 | Separate memory spaces by default | Shared process memory                                             |
| Parallel CPU execution | Can run on multiple CPU cores     | Limited for Python bytecode by the GIL in standard CPython builds |
| Overhead               | Generally higher                  | Generally lower                                                   |
| Communication          | Queues, pipes, shared memory      | Shared variables, queues, locks                                   |
| Best suited for        | CPU-bound tasks                   | I/O-bound tasks, such as network or file waiting                  |

Simple way to remember:

- CPU-bound task → consider multiprocessing.
- I/O-bound task → consider threading or asynchronous programming.

This is a general guideline; the best approach depends on the workload and the libraries involved.

## 3. Simple multiprocessing example using `Process`

```
from multiprocessing import Process
import os
def task():    
    print("Task running")    
    print("Process ID:", os.getpid())
if __name__ == "__main__":    
    p1 = Process(target=task)    
    p1.start()    
    p1.join()    
    print("Main process completed")
```

Explanation for an interview:

1. `Process(target=task)` creates a process that will execute the `task()` function.
2. `start()` starts the child process.
3. `join()` makes the main process wait until the child process finishes.
4. `os.getpid()` returns the ID of the process executing the code.

The `if __name__ == "__main__":` guard prevents unintended process creation when the module is imported, especially on Windows and when using the `spawn` start method.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.python.org\&sz=32)

Python 3.15.2 documentation+1



## 4. Multiprocessing using `Pool`

A process pool is useful when you want to distribute many tasks among a fixed number of worker processes.

```
from multiprocessing import Pool
def square(n):    
    return n * n
if __name__ == "__main__":    
    with Pool(processes=4) as pool:        
    results = pool.map(square, [1, 2, 3, 4, 5])    
    print(results)
```

Output:

```
[1, 4, 9, 16, 25]
```

Here, `Pool(processes=4)` creates four worker processes, and `map()` distributes the input values across the pool and returns the results in input order.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.python.org\&sz=32)

Python 3.15.2 documentation



### Important Pool methods

| Method          | Purpose                                                               |
| --------------- | --------------------------------------------------------------------- |
| `map()`         | Executes a function over multiple inputs and returns results in order |
| `apply()`       | Executes a function for one set of arguments                          |
| `map_async()`   | Submits multiple inputs asynchronously                                |
| `apply_async()` | Submits one function call asynchronously                              |
| `close()`       | Stops accepting new tasks                                             |
| `join()`        | Waits for worker processes to finish                                  |

## 5. What is the GIL, and how does multiprocessing overcome it?

Interview answer:

The GIL, or Global Interpreter Lock, is a mechanism in standard CPython builds that generally allows only one thread at a time to execute Python bytecode within a given interpreter.

Multiprocessing uses separate processes, each with its own Python interpreter and GIL. Therefore, CPU-bound Python code can execute in parallel across multiple CPU cores.

This makes multiprocessing particularly useful for CPU-intensive workloads.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.python.org\&sz=32)

Python 3.15.2 documentation+1



## 6. What are the disadvantages of multiprocessing?

- Memory overhead: Each process has its own memory space by default.
- Startup cost: Creating processes takes time.
- Communication overhead: Data often needs to be serialized and transferred between processes.
- Debugging complexity: Errors and synchronization issues can be harder to diagnose.
- Not always faster: Small tasks may take longer because of process-management overhead.

## 7. Common multiprocessing interview questions

Use these to prepare for follow-up questions:

1. What is the difference between multiprocessing and multithreading?
2. What is the GIL in Python?
3. What is the difference between `Process` and `Pool`?
4. What is the purpose of `start()` and `join()`?
5. How can processes share data?
6. What are `Queue`, `Pipe`, `Lock`, and `Manager`?
7. What is the difference between `map()` and `map_async()`?
8. Why is the `__main__` guard necessary?
9. What is the difference between CPU-bound and I/O-bound tasks?
10. How do you handle exceptions in child processes?

For more advanced interviews, also learn `concurrent.futures.ProcessPoolExecutor`, which provides a higher-level interface for running tasks in separate processes.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



## Practice interview question

Question: Why do we use `join()` in multiprocessing?

To create a new process

To wait for a child process to finish

To share memory between processes

To terminate a process immediately

Check answer

Correct!

`join()` blocks the calling process until the specified child process terminates, unless a timeout is provided.