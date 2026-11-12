# FastAPI Interview Guide

## 1. Synchronous and asynchronous Python

### Synchronous code

Synchronous tasks run one after another. Each task blocks the current thread
until it finishes.

```python
import time


def task1():
    print("Task 1 started")
    time.sleep(3)
    print("Task 1 completed")


def task2():
    print("Task 2 started")
    print("Task 2 completed")


task1()
task2()
```

Output:

```text
Task 1 started
Task 1 completed
Task 2 started
Task 2 completed
```

`task2()` starts only after `task1()` finishes.

### Asynchronous code

Asynchronous code can let other tasks run while it waits for an asynchronous
operation. It is useful for I/O-bound work such as network requests and
database queries.

```python
import asyncio


async def task1():
    print("Task 1 started")
    await asyncio.sleep(3)
    print("Task 1 completed")


async def task2():
    print("Task 2 started")
    print("Task 2 completed")


async def main():
    await asyncio.gather(task1(), task2())


asyncio.run(main())
```

Output:

```text
Task 1 started
Task 2 started
Task 2 completed
Task 1 completed
```

While `task1()` awaits, the event loop can run `task2()`. Async code does not
automatically make CPU-bound work faster.

### Synchronous vs. asynchronous

| Synchronous | Asynchronous |
| --- | --- |
| Runs operations sequentially | Lets tasks make progress during asynchronous waits |
| A blocking call holds up the current thread | An `await` can yield control to the event loop |
| Uses regular `def` functions | Uses `async def` and `await` |
| Common sleep function: `time.sleep()` | Async sleep function: `asyncio.sleep()` |
| Straightforward for simple operations | Useful for I/O-bound workloads |

**Analogy:** Synchronous work is like waiting at a counter until an order is
ready. Asynchronous work is like placing an order and doing something else
while it is prepared.

### Why use async in FastAPI?

> We use async in FastAPI to handle I/O-bound operations efficiently. While
> one request awaits a database query, API call, or other asynchronous
> operation, the event loop can work on other requests.

Remember:

- `async def` defines a coroutine function.
- `await` waits for an awaitable operation while yielding control.
- `asyncio` provides tools for running and coordinating asynchronous tasks.
- Calling blocking code inside an async function can still block the event
  loop.

## 2. Pydantic validation in FastAPI

Pydantic models describe and validate the shape of data. FastAPI uses them to
validate request bodies and generate API documentation.

### Define a model

```python
from pydantic import BaseModel, EmailStr, Field


class User(BaseModel):
    name: str
    age: int = Field(gt=18)
    email: EmailStr
```

In this model:

- `name` must be a string.
- `age` must be an integer greater than 18.
- `email` must be a valid email address. `EmailStr` requires the
  `email-validator` package.

### Use a model in a FastAPI endpoint

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()


class User(BaseModel):
    name: str
    age: int


@app.post("/users")
def create_user(user: User):
    return {
        "message": "User created successfully",
        "data": user,
    }
```

Example request body:

```json
{
  "name": "Vasu",
  "age": 25
}
```

FastAPI validates the request body against the `User` model. By default,
invalid request data results in a `422 Unprocessable Entity` response.

### Add field constraints

```python
from pydantic import BaseModel, Field


class Product(BaseModel):
    name: str = Field(min_length=3, max_length=50)
    price: float = Field(gt=0)
    quantity: int = Field(ge=1)
```

### Add custom field validation

```python
from pydantic import BaseModel, field_validator


class User(BaseModel):
    name: str

    @field_validator("name")
    @classmethod
    def validate_name(cls, value: str) -> str:
        if not value.isalpha():
            raise ValueError("Name must contain only letters")
        return value
```

### Interview answer

> I use Pydantic models in FastAPI to describe and validate incoming request
> data. I define field types and constraints with `BaseModel` and `Field`, and
> use `field_validator` for custom validation. FastAPI returns a validation
> error response when request data does not meet the model's requirements.

Quick review:

- `BaseModel` defines a validation model.
- `Field` adds constraints to a field.
- `field_validator` implements custom field validation.
- `422` is FastAPI's default status code for invalid request data.

## 3. Dependency injection with `Depends()`

FastAPI's `Depends()` declares that an endpoint needs a value provided by a
dependency. Dependencies are commonly used to share request data, database
connections, and authentication logic.

### Accept request data

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()


class User(BaseModel):
    name: str
    age: int


@app.post("/users")
def create_user(user: User):
    return {"name": user.name, "age": user.age}
```

FastAPI parses and validates the request body using the Pydantic model.

### Provide a database connection

```python
from fastapi import Depends, FastAPI

app = FastAPI()


def get_db():
    db = create_db_connection()  # Replace with your database setup.
    try:
        yield db
    finally:
        db.close()


@app.get("/users")
def get_users(db=Depends(get_db)):
    return db.fetch_users()
```

`Depends(get_db)` tells FastAPI to call `get_db()` and provide the yielded
connection to the endpoint. `create_db_connection()` and `fetch_users()` are
placeholders for the application's database implementation.

### Provide authentication with JWT

```python
from fastapi import Depends, FastAPI
from fastapi.security import OAuth2PasswordBearer

app = FastAPI()
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/login")


def get_current_user(token: str = Depends(oauth2_scheme)):
    return validate_jwt(token)  # Replace with your JWT validation logic.


@app.get("/profile")
def get_profile(user=Depends(get_current_user)):
    return {"user": user}
```

`OAuth2PasswordBearer` extracts the Bearer token from the request. The
`validate_jwt()` placeholder should verify the token's signature and
expiration, then identify the user.

### Interview answer

> In FastAPI, I use Pydantic models for request data and `Depends()` to inject
> reusable dependencies such as database connections. For authentication, I
> use a dependency to extract and validate a JWT. This keeps endpoint logic
> organized and reusable.
