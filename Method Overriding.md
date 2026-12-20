# 🐟 Method Overriding-Fish and Shark Class Inheritance in Python

## 🧠 AIM:
To write a Python program that demonstrates class inheritance by creating a parent class `Fish` with a method `type`, and a child class `Shark` that overrides the `type` method.

## 📋 ALGORITHM:

1. Define the `Fish` class with a method named `type()` that prints `"fish"`.
2. Define the `Shark` class as a subclass of `Fish`, and override the `type()` method to print `"shark"`.
3. Create an instance of the `Fish` class named `obj_goldfish`.
4. Create an instance of the `Shark` class named `obj_hammerhead`.
5. Use a `for` loop to iterate over both objects.
6. Within the loop, call the `type()` method using the loop variable.
7. Output will demonstrate method overriding: printing `"fish"` and `"shark"` accordingly.

## 💻 PROGRAM:
```
# Parent class
class Fish:
    def type(self):
        print("This is a general fish.")

# Child class inheriting from Fish
class Shark(Fish):
    # Overriding the type method
    def type(self):
        print("This is a shark, a predatory fish.")

# Creating objects of parent and child classes
fish = Fish()
shark = Shark()

# Calling the type method
fish.type()
shark.type()
```
## OUTPUT
```
This is a general fish.
This is a shark, a predatory fish.
```
## RESULT
Thus, class inheritance was successfully demonstrated in Python by creating the parent class Fish with the type method and the child class Shark that overrides it.
