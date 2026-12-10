# Python OOP: Operator Overloading (Less Than `<`)

## 🎯 Aim

To write a Python program that demonstrates **Operator Overloading** by overloading the less than (`<`) operator using a user-defined class.

## 📘 Description

- **Class: `A`**
  - Uses the `__init__()` constructor to initialize the object with an attribute `a`.
  - Defines the special method `__lt__()` to overload the less than (`<`) operator.
  - Compares the values of two objects and returns the appropriate message.

## 🧠 Algorithm

1. Start the program.
2. Create a class named `A`.
3. Define the `__init__()` constructor to initialize the attribute `a`.
4. Define the `__lt__()` method to overload the less than (`<`) operator.
5. Check whether `self.a` is less than `o.a`.
6. If true, return `"ob1 is less than ob2"`.
7. Otherwise, return `"ob2 is less than ob1"`.
8. Create two objects, `ob1` and `ob2`, with different values.
9. Use the less than (`<`) operator to compare the objects.
10. Display the result.
11. Stop the program.

## 💻 Program

```python id="h7k3p2"
class A:
    def __init__(self, a):
        self.a = a

    def __lt__(self, o):
        if self.a < o.a:
            return "ob1 is less than ob2"
        else:
            return "ob2 is less than ob1"


ob1 = A(2)
ob2 = A(3)

print(ob1 < ob2)
```

## 📤 Output

```text id="v5m8n1"
ob1 is less than ob2
```

## ✅ Result

Thus, the Python program successfully demonstrates **Operator Overloading** by defining the `__lt__()` special method to customize the behavior of the less than (`<`) operator for user-defined objects.
