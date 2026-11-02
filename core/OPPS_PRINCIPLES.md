## What does "Abstraction" mean?
---------------------------------
Abstraction means hiding the complicated internal details and showing only what you need to use.

Think about a car 🚗.

When you drive a car, you use:

Steering wheel → to steer
Accelerator → to increase speed
Brake → to stop

You don't need to know:

How the engine burns fuel
How the transmission works
How the fuel injection system works
How the braking mechanism works internally

Those complicated details are hidden from you.

You only see the essential features you need.

That's abstraction.


Abstraction hides complex details and exposes only essential features.
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

from abc import ABC,abstractmethod

class Animal(ABC):
    def __init__(self,name):
        self.animal = name
    @abstractmethod
    def sound(self):
        pass

class Dog(Animal):
    def __init__(self,name='dog'):
        super().__init__(name)

    def sound(self):
        return "bark..bark"

class Cat(Animal):
    def __init__(self,name='cat'):
        super().__init__(name)

    def sound(self):
        return "meow..meow"

cobj = Cat()
print(cobj.sound())

dobj = Dog()

print(dobj.sound())






========================================================================================================================================================================================================================================================================================================================================================================================





## What does "Encapsulation" mean?

Encapsulation means keeping data and the code that works with that data together inside a class, and controlling how outside code can access or change that data.

Think about an ATM 🏧.

You have a bank balance, but you cannot directly walk into the bank's internal system and change it:

Balance = ₹50,000

Instead, you use controlled operations:

Deposit money
Withdraw money
Check balance

The internal data is protected.

class BankAccount:
    def __init__(self):
        self.__balance = 0

    def set_balance(self,amount):
        self.__balance +=amount
    def get_balance(self):
        return self.__balance
ba = BankAccount()
ba.set_balance(50000)
print(ba.get_balance())



========================================================================================================================================================================================================================================================================================================================================================================================
Polymorphism allows using the same method name with different implementations.

Method Overriding

# 1
class Animal:
    def sound(self):
        return "Some sound"
class Dog(Animal):
    def sound(self):  # Overriding parent method
        return "Bark"

class Cat(Animal):
    def sound(self):
        return "Meow"
animals = [Dog(), Cat()]
for animal in animals:
    print(animal.sound())

----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Method Overloading (Not Native in Python)
Python does not support method overloading, but we can achieve it using default arguments.


class Math:
    def add(self, a, b, c=0):  # Overloading using default argument
        return a + b + c
math_obj = Math()
print(math_obj.add(2, 3))      # Output: 5
print(math_obj.add(2, 3, 4))   # Output: 9

 ========================================================================================================================================================================================================================================================================================================================================================================================​


Inheriting the properties from one class to another class.

single Inheritance :
--------------------
class Parent:
    def show(self):
        print("This is Parent class")

class Child(Parent):  # Inheriting Parent class
    def display(self):
        print("This is Child class")

obj = Child()
obj.show()    # Output: This is Parent class
obj.display() # Output: This is Child class


Multiple Inheritance :
-----------------------

class A:
    def method_A(self):
        print("Class A method")

class B:
    def method_B(self):
        print("Class B method")

class C(A, B):  # Inheriting both A and B
    def method_C(self):
        print("Class C method")

obj = C()
obj.method_A()  # Output: Class A method
obj.method_B()  # Output: Class B method


multilevel Inheritance:
-----------------------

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
obj.parent_method()       # Output: Parent method
obj.child_method()    




