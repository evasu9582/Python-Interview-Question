# Multithreading in Python — Interview Explanation

## 1. What is multithreading in Python?

Interview answer:

Multithreading is a programming technique in which multiple threads execute within a single process. Threads share the same memory space and resources, allowing them to communicate and share data easily.

In Python, we use the built-in `threading` module to create and manage threads.

Multithreading is especially useful for I/O-bound tasks, where a program spends time waiting for operations such as API requests, file operations, or database queries.

Examples:

- Downloading multiple files simultaneously
- Making multiple API calls
- Reading and writing files
- Handling network requests
- Performing background tasks while a program remains responsive

## 2. Simple multithreading example

```
import threading import time
def task(name):    
    print(f"{name} started")    
    time.sleep(2)    
    print(f"{name} completed")
t1 = threading.Thread(target=task, args=("Thread 1",))
t2 = threading.Thread(target=task, args=("Thread 2",))
t1.start()
t2.start()
t1.join()
t2.join()
print("Main thread completed")
```

How to explain this in an interview:

1. `threading.Thread()` creates a new thread.
2. `target=task` specifies the function the thread executes.
3. `args=("Thread 1",)` passes arguments to the function.
4. `start()` begins execution of the thread.
5. `join()` makes the main thread wait for the worker thread to finish.

Both threads sleep concurrently, so the total waiting time is approximately two seconds rather than four, excluding overhead.

The order of the output from the two threads may vary because the scheduler controls their execution.

## 3. Difference between multithreading and multiprocessing

This is a very common interview question.

| Feature                  | Multithreading                                | Multiprocessing                                    |
| ------------------------ | --------------------------------------------- | -------------------------------------------------- |
| Basic unit               | Thread                                        | Process                                            |
| Memory                   | Shared within the process                     | Separate by default                                |
| Creation overhead        | Usually lower                                 | Usually higher                                     |
| Communication            | Shared objects, synchronization               | Queues, pipes, shared memory                       |
| Best suited for          | I/O-bound tasks                               | CPU-bound tasks                                    |
| Parallel Python bytecode | Limited by the GIL in standard CPython builds | Can execute across CPU cores in separate processes |

Interview tip: For standard CPython, multithreading is usually a good choice for I/O-bound tasks, while multiprocessing is often better for CPU-bound Python code. Some CPython builds support free-threaded execution, and some native libraries release the GIL, so this distinction is not absolute.

## 4. What is the GIL in Python?

Interview answer:

GIL stands for Global Interpreter Lock. In standard CPython builds, it is a lock that generally allows only one thread at a time to execute Python bytecode within an interpreter.

Because of the GIL, CPU-intensive Python code may not become faster simply by adding threads.

However, threads can still improve I/O-bound performance because they can do other work while one thread waits for an operation to complete.

## 5. What is the difference between `start()` and `run()`?

Interview answer:

- `start()` starts a new thread and arranges for its `run()` method to execute in that thread.
- `run()` executes the thread's target function directly when called as a normal method; calling it directly does not start a new thread.

Example:

```
import threadingdef display():    print("Hello from thread")t = threading.Thread(target=display)t.start()  # Executes in a new threadt.join()
```

If you call `t.run()` directly instead, the function executes in the calling thread.

## 6. What is a race condition?

A race condition occurs when multiple threads access or modify shared data concurrently, and the result depends on the timing or ordering of their operations.

For example:

```
import threading
counter = 0
lock = threading.Lock()
def increment():    
    global counter    
    for _ in range(10000):        
        with lock:            
            counter += 1t1 = threading.Thread(target=increment)
t2 = threading.Thread(target=increment)
t1.start()
t2.start()
t1.join()
t2.join()
print(counter)
```

Expected output:

```
20000
```

The `Lock` protects the increment operation so the two threads cannot execute that critical section simultaneously. This avoids lost updates.

## 7. Important threading methods

| Method             | Purpose                                     |
| ------------------ | ------------------------------------------- |
| `start()`          | Starts a thread                             |
| `run()`            | Contains or invokes the thread's work       |
| `join()`           | Waits for a thread to finish                |
| `is_alive()`       | Checks whether a thread is still running    |
| `current_thread()` | Returns the current thread object           |
| `active_count()`   | Returns the number of active thread objects |

## 8. Common multithreading interview questions

1. What is multithreading in Python?
2. Why is multithreading useful for I/O-bound tasks?
3. What is the GIL?
4. What is a race condition?
5. What is a thread lock, and why do we need it?
6. What is the difference between `start()` and `run()`?
7. What is the difference between a process and a thread?
8. What are daemon threads?
9. How do you share data safely between threads?
10. What is the difference between `threading.Thread` and `ThreadPoolExecutor`?

## Practice interview question

Question: In standard CPython, which task is generally the best fit for multithreading?

Performing a large CPU-intensive calculation using pure Python

Making multiple network API requests

Performing complex mathematical calculations across CPU cores

Replacing all multiprocessing code

Check answer

Correct!

Network requests often spend time waiting for responses. Multithreading lets other threads perform work during that waiting time, improving throughput in suitable applications.