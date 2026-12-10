# Python OOP: Abstract Class & Method Example

## 🎯 Aim

To create an **abstract class** named `Shape` with an abstract method `calculate_area()` and implement this method in two subclasses, `Rectangle` and `Circle`, to calculate their respective areas.

## 📘 Description

- **Abstract Class: `Shape`**
  - Inherits from the `ABC` class.
  - Defines the abstract method `calculate_area()` using the `@abstractmethod` decorator.

- **Subclass: `Rectangle`**
  - Inherits from `Shape`.
  - Initializes `length` and `breadth` with default values.
  - Implements `calculate_area()` to calculate the area of a rectangle.

- **Subclass: `Circle`**
  - Inherits from `Shape`.
  - Initializes `radius` with a default value.
  - Implements `calculate_area()` to calculate the area of a circle.

## 🧠 Algorithm

1. Start the program.
2. Import `ABC` and `abstractmethod` from the `abc` module.
3. Create an abstract class named `Shape`.
4. Define the abstract method `calculate_area()` inside the `Shape` class.
5. Create the `Rectangle` class inheriting from `Shape`.
6. Initialize the rectangle's length and breadth with default values.
7. Implement `calculate_area()` to calculate the rectangle's area.
8. Create the `Circle` class inheriting from `Shape`.
9. Initialize the circle's radius with a default value.
10. Implement `calculate_area()` to calculate the circle's area.
11. Create objects of `Rectangle` and `Circle`.
12. Call `calculate_area()` for both objects and display the results.
13. Stop the program.

## 💻 Program

```python
from abc import ABC, abstractmethod
import math

class Shape(ABC):
    @abstractmethod
    def calculate_area(self):
        pass


class Rectangle(Shape):
    def __init__(self, length=10, breadth=5):
        self.length = length
        self.breadth = breadth

    def calculate_area(self):
        return self.length * self.breadth


class Circle(Shape):
    def __init__(self, radius=7):
        self.radius = radius

    def calculate_area(self):
        return math.pi * self.radius ** 2


r = Rectangle()
c = Circle()

print("Area of Rectangle:", r.calculate_area())
print("Area of Circle:", round(c.calculate_area(), 2))
```

## 📤 Output

```text
Area of Rectangle: 50
Area of Circle: 153.94
```

## ✅ Result

Thus, the Python program successfully demonstrates **Abstract Classes and Abstract Methods** using the `Shape` abstract class and its subclasses `Rectangle` and `Circle`. Both subclasses provide their own implementation of the `calculate_area()` method.
