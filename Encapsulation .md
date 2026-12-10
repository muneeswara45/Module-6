# Python OOP: Encapsulation with Private Members

## 🎯 Aim

To implement **Encapsulation** in Python by defining a class named `Rectangle` with private member variables `__length` and `__breadth`, and displaying their values using a class method.

## 📘 Description

- **Class: `Rectangle`**
  - Contains two private attributes: `__length` and `__breadth`.
  - Uses the `__init__()` constructor to initialize the private variables.
  - Defines a method to display the values of the private attributes from within the class.

## 🧠 Algorithm

1. Start the program.
2. Define a class named `Rectangle`.
3. Declare two private attributes, `__length` and `__breadth`.
4. Use the `__init__()` constructor to initialize these attributes.
5. Define a method named `display()` to print the private variable values.
6. Create an object of the `Rectangle` class.
7. Call the `display()` method to display the values.
8. Stop the program.

## 💻 Program

```python id="k8p4w2"
class Rectangle:
    def __init__(self):
        self.__length = 10
        self.__breadth = 5

    def display(self):
        print("Length:", self.__length)
        print("Breadth:", self.__breadth)


obj = Rectangle()
obj.display()
```

## 📤 Output

```text id="m4n2x7"
Length: 10
Breadth: 5
```

## ✅ Result

Thus, the Python program successfully demonstrates **Encapsulation** by declaring `__length` and `__breadth` as private attributes and accessing them through a method defined inside the `Rectangle` class.
