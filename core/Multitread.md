# Multithreading in Python: Interview Guide

## 1. What is multithreading?

Multithreading runs multiple threads within a single process. Threads share the
process's memory and resources, which can make it convenient to share data.

Python's built-in `threading` module creates and manages threads. Multithreading
is commonly useful for **I/O-bound** tasks, where a program spends time waiting
for operations such as API requests, file access, or database queries.

Common examples include:

- Downloading multiple files.
- Making multiple API requests.
- Reading or writing files.
- Handling network requests.
- Running background work while keeping an application responsive.

## 2. A simple multithreading example

```python
import threading
import time


def task(name):
    print(f"{name} started")
    time.sleep(2)
    print(f"{name} completed")


thread1 = threading.Thread(target=task, args=("Thread 1",))
thread2 = threading.Thread(target=task, args=("Thread 2",))

thread1.start()
thread2.start()

thread1.join()
thread2.join()
print("Main thread completed")
```

How it works:

1. `threading.Thread()` creates a thread.
2. `target=task` sets the function the thread will run.
3. `args=("Thread 1",)` passes arguments to that function.
4. `start()` begins the thread.
5. `join()` makes the main thread wait for the worker to finish.

The two waits overlap, so the total sleep time is about two seconds rather than
four, excluding overhead. The order of the messages from each worker may vary.

## 3. Multithreading vs. multiprocessing

| Feature | Multithreading | Multiprocessing |
| --- | --- | --- |
| Basic unit | Thread | Process |
| Memory | Shared within a process | Separate by default |
| Creation overhead | Usually lower | Usually higher |
| Communication | Shared objects and synchronization | Queues, pipes, or shared memory |
| Common use | I/O-bound tasks | CPU-bound tasks |
| Python bytecode execution | Limited by the GIL in standard CPython builds | Processes can run on separate CPU cores |

> **Interview tip:** In standard CPython, multithreading is often a good fit
> for I/O-bound work, while multiprocessing is often a better fit for
> CPU-bound Python code. This is not absolute: some native libraries release
> the GIL, and some CPython builds support free-threaded execution.

## 4. What is the GIL?

GIL stands for **Global Interpreter Lock**. In standard CPython builds, it
generally allows only one thread at a time to execute Python bytecode within an
interpreter.

Because of the GIL, adding threads does not necessarily make CPU-intensive
Python code run faster. Threads can still improve I/O-bound workloads because
other threads can work while one thread waits for I/O.

## 5. What is the difference between `start()` and `run()`?

- `start()` starts a new thread and arranges for its `run()` method to execute
  in that thread.
- Calling `run()` directly executes the thread's target in the current thread;
  it does not start a new thread.

```python
import threading


def display():
    print("Hello from the thread")


thread = threading.Thread(target=display)
thread.start()
thread.join()
```

Calling `thread.run()` directly instead would execute `display()` in the
calling thread.

## 6. What is a race condition?

A race condition occurs when multiple threads access or modify shared data and
the result depends on the timing of their operations. A lock can protect a
critical section so only one thread at a time can update shared state.

```python
import threading

counter = 0
lock = threading.Lock()


def increment():
    global counter
    for _ in range(10_000):
        with lock:
            counter += 1


thread1 = threading.Thread(target=increment)
thread2 = threading.Thread(target=increment)

thread1.start()
thread2.start()
thread1.join()
thread2.join()

print(counter)
```

Output:

```text
20000
```

The lock protects each increment, preventing the threads from updating the
counter at the same time and losing updates.

## 7. Useful threading methods

| Method | Purpose |
| --- | --- |
| `start()` | Starts a thread |
| `run()` | Runs the thread's target; calling it directly does not start a thread |
| `join()` | Waits for a thread to finish |
| `is_alive()` | Checks whether a thread is still running |
| `threading.current_thread()` | Returns the current thread object |
| `threading.active_count()` | Returns the number of active thread objects |

## 8. Common interview questions

1. What is multithreading in Python?
2. Why is multithreading useful for I/O-bound tasks?
3. What is the GIL?
4. What is a race condition?
5. What is a thread lock, and why is it useful?
6. What is the difference between `start()` and `run()`?
7. What is the difference between a process and a thread?
8. What are daemon threads?
9. How can threads share data safely?
10. What is the difference between `threading.Thread` and
    `ThreadPoolExecutor`?

## 9. Practice question

**Question:** In standard CPython, which task is generally a good fit for
multithreading?

- Performing a large CPU-intensive calculation using pure Python.
- Making multiple network API requests.
- Performing complex calculations across CPU cores.
- Replacing all multiprocessing code.

**Answer: Making multiple network API requests.**

Network requests often spend time waiting for responses. In suitable
applications, other threads can do work during that wait, improving
throughput.
