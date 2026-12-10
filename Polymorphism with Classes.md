# Python OOP: Polymorphism with Classes

## 🎯 Aim

To write a Python program that demonstrates **Polymorphism** by creating two classes, `Beans` and `Mango`, and using a generic function to display their type and color.

## 📘 Description

- **Class: `Beans`**
  - Defines the `type()` method to display `"Vegetable"`.
  - Defines the `color()` method to display `"Green"`.

- **Class: `Mango`**
  - Defines the `type()` method to display `"Fruit"`.
  - Defines the `color()` method to display `"Yellow"`.

- **Generic Function: `func(obj)`**
  - Accepts any object as an argument.
  - Calls the `type()` and `color()` methods of the given object.

## 🧠 Algorithm

1. Start the program.
2. Create a class named `Beans`.
3. Define the `type()` method to print `"Vegetable"`.
4. Define the `color()` method to print `"Green"`.
5. Create another class named `Mango`.
6. Define the `type()` method to print `"Fruit"`.
7. Define the `color()` method to print `"Yellow"`.
8. Define a generic function named `func(obj)`.
9. Call the `type()` and `color()` methods using the object passed to the function.
10. Create objects of the `Beans` and `Mango` classes.
11. Pass both objects to the `func()` function.
12. Display the results and stop the program.

## 💻 Program

```python id="m8p4x2"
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


def func(obj):
    obj.type()
    obj.color()


obj_beans = Beans()
obj_mango = Mango()

func(obj_beans)
func(obj_mango)
```

## 📤 Output

```text id="n6v2k9"
Vegetable
Green
Fruit
Yellow
```

## ✅ Result

Thus, the Python program successfully demonstrates **Polymorphism** by using a single generic function to call the same methods on different objects belonging to the `Beans` and `Mango` classes.
