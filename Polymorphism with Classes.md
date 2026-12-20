# # 🐍 Python OOP: Polymorphism with Classes

## 🎯 AIM

To create two specific classes — `Beans` and `Mango`. Then, create a **generic function** that can accept any object and determine its **type** (Fruit or Vegetable) and **color**, using polymorphism.

---

## 🧠 ALGORITHM

1. **Create Class `Beans`**:
   - Define `type()` method that prints `"Vegetable"`.
   - Define `color()` method that prints `"Green"`.

2. **Create Class `Mango`**:
   - Define `type()` method that prints `"Fruit"`.
   - Define `color()` method that prints `"Yellow"`.

3. **Define Generic Function `func(obj)`**:
   - Call `obj.type()` and `obj.color()` — this works with both `Beans` and `Mango` objects, showcasing **polymorphism**.

4. **Create Objects**:
   - Instantiate `Beans` and `Mango`.
   - Pass them to `func()` and execute the program.

---

## 💻 Program
```
class Beans:
    def type(self):
        print("Vegetable")

    def color(self):
        print("Green")


class Mango:
    def type(self):
        print("Fruit")

    def color(self):
        print("Yellow")


# Generic function using polymorphism
def describe(obj):
    obj.type()
    obj.color()


# Creating objects
beans = Beans()
mango = Mango()

# Passing different objects to the same generic function
print("Beans:")
describe(beans)

print("\nMango:")
describe(mango)
```
## Output
```
Beans:
Vegetable
Green

Mango:
Fruit
Yellow
```
## Result
Thus, polymorphism was successfully demonstrated in Python by creating the Beans and Mango classes and passing objects of both classes to a single generic function describe() to determine their type and color.
