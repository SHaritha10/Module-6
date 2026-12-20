# 🐍 Python OOP: Encapsulation with Private Members

## 🎯 AIM

To implement **Encapsulation** in Python by defining a class `Rectangle` with **private member variables** `__length` and `__breadth`.

---

## 🧠 ALGORITHM

1. **Define the Class**:
   - Create a class `Rectangle` with two private attributes: `__length` and `__breadth`.

2. **Initialize Variables**:
   - Use the `__init__()` constructor to set initial values for `__length` and `__breadth`.

3. **Print Values**:
   - Display the private variables from within the class to demonstrate access.

4. **Instantiate the Object**:
   - Create an object of the `Rectangle` class to trigger the constructor.

---

## 💻 Program
```
class Rectangle:
    def __init__(self, length=10, breadth=5):
        # Private member variables
        self.__length = length
        self.__breadth = breadth

    # Getter methods
    def get_length(self):
        return self.__length

    def get_breadth(self):
        return self.__breadth

    # Setter methods
    def set_length(self, length):
        if length > 0:
            self.__length = length
        else:
            print("Length must be positive.")

    def set_breadth(self, breadth):
        if breadth > 0:
            self.__breadth = breadth
        else:
            print("Breadth must be positive.")

    # Method to calculate area
    def calculate_area(self):
        return self.__length * self.__breadth


# Creating an object
rect = Rectangle()

print("Initial Length:", rect.get_length())
print("Initial Breadth:", rect.get_breadth())
print("Initial Area:", rect.calculate_area())

# Modifying private variables using setter methods
rect.set_length(15)
rect.set_breadth(8)

print("\nUpdated Length:", rect.get_length())
print("Updated Breadth:", rect.get_breadth())
print("Updated Area:", rect.calculate_area())
```
## Output
```
Initial Length: 10
Initial Breadth: 5
Initial Area: 50

Updated Length: 15
Updated Breadth: 8
Updated Area: 120
```
## Result
Thus, encapsulation was successfully implemented in Python by defining the Rectangle class with private member variables __length and __breadth, and accessing or modifying them safely through getter and setter methods.
