# Method Overriding – Fish and Shark Class Inheritance in Python

## 🎯 Aim

To write a Python program that demonstrates **Method Overriding** by creating a parent class `Fish` with a method `type()` and a child class `Shark` that overrides the same method.

## 📘 Description

- **Parent Class: `Fish`**
  - Defines a method named `type()` that prints `"fish"`.

- **Child Class: `Shark`**
  - Inherits from the `Fish` class.
  - Overrides the `type()` method to print `"shark"`.

- **Objects**
  - `obj_goldfish`: Object of the `Fish` class.
  - `obj_hammerhead`: Object of the `Shark` class.

## 🧠 Algorithm

1. Start the program.
2. Define a parent class named `Fish`.
3. Create a method `type()` that prints `"fish"`.
4. Define a child class named `Shark` that inherits from `Fish`.
5. Override the `type()` method in the `Shark` class to print `"shark"`.
6. Create an object of the `Fish` class named `obj_goldfish`.
7. Create an object of the `Shark` class named `obj_hammerhead`.
8. Store both objects in a list.
9. Use a `for` loop to iterate through the objects.
10. Call the `type()` method for each object.
11. Stop the program.

## 💻 Program

```python id="q7m2v9"
class Fish:
    def type(self):
        print("fish")


class Shark(Fish):
    def type(self):
        print("shark")


obj_goldfish = Fish()
obj_hammerhead = Shark()

for obj in (obj_goldfish, obj_hammerhead):
    obj.type()
```

## 📤 Output

```text id="p5x8c3"
fish
shark
```

## ✅ Result

Thus, the Python program successfully demonstrates **Method Overriding**. The `Shark` class inherits from the `Fish` class and provides its own implementation of the `type()` method.
