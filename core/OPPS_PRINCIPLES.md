# Object-Oriented Programming Principles

## Abstraction

Abstraction means hiding complicated internal details and showing only what you
need to use.

Think about a car 🚗. When you drive a car, you use the steering wheel to steer,
the accelerator to increase speed, and the brake to stop. You do not need to
know how the engine burns fuel, how the transmission works, or how the braking
mechanism works internally. Those details are hidden, and you only see the
essential features you need.

```python
from abc import ABC, abstractmethod


class Animal(ABC):
    def __init__(self, name):
        self.name = name

    @abstractmethod
    def sound(self):
        pass


class Dog(Animal):
    def __init__(self, name="dog"):
        super().__init__(name)

    def sound(self):
        return "Bark, bark"


class Cat(Animal):
    def __init__(self, name="cat"):
        super().__init__(name)

    def sound(self):
        return "Meow, meow"


cat = Cat()
print(cat.sound())

dog = Dog()
print(dog.sound())
```

Abstraction hides complex details and exposes only essential features.

## Encapsulation

Encapsulation means keeping data and the code that works with that data
together inside a class, and controlling how outside code can access or change
that data.

Think about an ATM 🏧. You have a bank balance, but you cannot directly change
the bank's internal system. Instead, you use controlled operations to deposit
money, withdraw money, or check your balance.

```python
class BankAccount:
    def __init__(self):
        self.__balance = 0

    def set_balance(self, amount):
        self.__balance += amount

    def get_balance(self):
        return self.__balance


account = BankAccount()
account.set_balance(50_000)
print(account.get_balance())
```

## Polymorphism

Polymorphism allows the same method name to have different implementations.

### Method overriding

```python
class Animal:
    def sound(self):
        return "Some sound"


class Dog(Animal):
    def sound(self):
        return "Bark"


class Cat(Animal):
    def sound(self):
        return "Meow"


animals = [Dog(), Cat()]
for animal in animals:
    print(animal.sound())
```

### Method overloading (not native to Python)

Python does not support method overloading in the same way as some other
languages. A common alternative is to use default arguments.

```python
class Math:
    def add(self, a, b, c=0):
        return a + b + c


math_obj = Math()
print(math_obj.add(2, 3))  # Output: 5
print(math_obj.add(2, 3, 4))  # Output: 9
```

## Inheritance

Inheritance allows one class to reuse properties and methods from another
class.

### Single inheritance

```python
class Parent:
    def show(self):
        print("This is the parent class")


class Child(Parent):
    def display(self):
        print("This is the child class")


obj = Child()
obj.show()  # Output: This is the parent class
obj.display()  # Output: This is the child class
```

### Multiple inheritance

```python
class A:
    def method_a(self):
        print("Class A method")


class B:
    def method_b(self):
        print("Class B method")


class C(A, B):
    def method_c(self):
        print("Class C method")


obj = C()
obj.method_a()  # Output: Class A method
obj.method_b()  # Output: Class B method
```

### Multilevel inheritance

```python
class Grandparent:
    def grandparent_method(self):
        print("Grandparent method")


class Parent(Grandparent):
    def parent_method(self):
        print("Parent method")


class Child(Parent):
    def child_method(self):
        print("Child method")


obj = Child()
obj.grandparent_method()  # Output: Grandparent method
obj.parent_method()  # Output: Parent method
obj.child_method()  # Output: Child method
```
