In Python, Synchronous and Asynchronous describe how tasks are executed.

### 1. Synchronous (Sync)

- Tasks execute one after another.
- The next task waits until the current task finishes.
- It is a blocking operation.

Example:

```
import timedef task1():    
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

```
Task 1 started
Task 1 completed
Task 2 started
Task 2 completed
```

Task 2 waits until Task 1 finishes.

### 2. Asynchronous (Async)

- Tasks can make progress while waiting for other tasks.
- It does not block the event loop while awaiting asynchronous operations.
- It is useful for API calls, database queries and network operations.

Example:

```
import asyncioasync 
def task1():    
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

```
Task 1 started
Task 2 started
Task 2 completed
Task 1 completed
```

Task 2 runs while Task 1 is waiting.

### 3. Difference between Sync and Async

| Synchronous                  | Asynchronous                               |
| ---------------------------- | ------------------------------------------ |
| Executes tasks one by one    | Allows tasks to make progress during waits |
| Blocking                     | Non-blocking during async waits            |
| Uses normal `def`            | Uses `async def`                           |
| Uses `time.sleep()`          | Uses `await asyncio.sleep()`               |
| Simpler for basic operations | Useful for I/O-intensive operations        |

### 4. Real-time example

- Synchronous: You order food at a counter and wait until your order is ready before doing anything else.
- Asynchronous: You place your order, sit down, and do other work while the food is being prepared.

### 5. Common interview question

Q: Why do we use async in FastAPI?

Answer:

"We use async in FastAPI to handle multiple requests efficiently, especially when performing I/O operations such as database queries, API calls and network requests. It allows the application to handle other tasks while waiting for an operation to complete."

Remember:

- `async` defines an asynchronous function.
- `await` waits for an asynchronous operation without blocking the event loop.
- `asyncio` helps manage asynchronous tasks.


In Python, we use Pydantic to validate data in FastAPI.

Pydantic checks whether the incoming data has the correct type, format and required fields.

### 1. Simple example

```
from pydantic import BaseModel, EmailStr, Fieldclass User(BaseModel):    name: str    age: int = Field(gt=18)    email: EmailStr
```

Here:

- `name` must be a string.
- `age` must be greater than 18.
- `email` must be a valid email address.

### 2. Using Pydantic in FastAPI

```
from fastapi import FastAPIfrom pydantic import BaseModelapp = FastAPI()class User(BaseModel):    name: str    age: int@app.post("/users")def create_user(user: User):    return {        "message": "User created successfully",        "data": user    }
```

When a user sends data:

```
{
    "name": "Vasu",
    "age": 25
}
```

FastAPI validates the data automatically using Pydantic.

If the data is invalid, FastAPI returns a 422 Unprocessable Entity response by default.

### 3. Custom validation using Field

```
from pydantic import BaseModel, Fieldclass 
Product(BaseModel):    
    name: str = Field(min_length=3, max_length=50)    
    price: float = Field(gt=0)    
    quantity: int = Field(ge=1)
```

### 4. Custom validation using field_validator

```
from pydantic import BaseModel, field_validator
class User(BaseModel):    
    name: str    
    @field_validator("name")    
@classmethod    
def validate_name(cls, value):        
    if not value.isalpha():            
        raise ValueError("Name must contain only letters")        
    return value
```

### 5. Interview answer

"I used Pydantic models in FastAPI to validate incoming request data. I defined the required fields and their data types using BaseModel. I used Field to apply validations like minimum length, maximum length and numeric ranges. For custom validation, I used field_validator. If the incoming data is invalid, FastAPI automatically returns a validation error."

Remember:

- `BaseModel` – Creates a validation model.
- `Field` – Adds validation rules.
- `field_validator` – Performs custom field validation.
- `422` – Default request validation error in FastAPI.

