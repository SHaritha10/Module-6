# 🐍 Python OOP: Operator Overloading (Less Than `<`)

## 🎯 AIM

To write a Python program that demonstrates **operator overloading** by overloading the **less than (`<`)** operator using a custom class.

---

## 🧠 ALGORITHM

1. **Create Class `A`**:
   - Define the `__init__()` method to initialize the object with a value `a`.

2. **Overload the `<` Operator**:
   - Define the `__lt__()` method with logic:
     - If `self.a < o.a`, return `"ob1 is less than ob2"`
     - Else, return `"ob2 is less than ob1"`

3. **Create Objects**:
   - Instantiate two objects `ob1` and `ob2` with values.

4. **Use `<` Operator**:
   - Use `print(ob1 < ob2)` to trigger the overloaded behavior.

---

## 💻 Program
```
class Box:
    def __init__(self, weight):
        self.weight = weight

    # Overloading the less than (<) operator
    def __lt__(self, other):
        return self.weight < other.weight


# Creating objects of the Box class
box1 = Box(15)
box2 = Box(25)

# Comparing objects using the overloaded < operator
if box1 < box2:
    print("Box 1 is lighter than Box 2.")
else:
    print("Box 1 is not lighter than Box 2.")

print("Is box1 < box2?", box1 < box2)
print("Is box2 < box1?", box2 < box1)
```
## Output
```
Box 1 is lighter than Box 2.
Is box1 < box2? True
Is box2 < box1? False
```
## Result
Thus, operator overloading was successfully demonstrated in Python by overloading the less than (<) operator using the __lt__ special method in a custom class.
