# 🐍 Python OOP: Abstract Class & Method Example

## 🎯 AIM

To create an **abstract class** named `Shape` with an **abstract method** `calculate_area`, and implement this method in two subclasses: `Rectangle` and `Circle`.

---

## 🧠 ALGORITHM

1. **Import ABC module**:
   - Use `from abc import ABC, abstractmethod` to define abstract classes and methods.

2. **Create Abstract Class `Shape`**:
   - Define an abstract method `calculate_area()` with `@abstractmethod`.

3. **Create Subclass `Rectangle`**:
   - Set default values for `length` and `breadth`.
   - Override `calculate_area()` to compute the rectangle area.

4. **Create Subclass `Circle`**:
   - Set default value for `radius`.
   - Override `calculate_area()` to compute the circle area.

5. **Create Objects & Call Methods**:
   - Instantiate `Rectangle` and `Circle`.
   - Call their `calculate_area()` methods.

---

## 💻 Program
```
from abc import ABC, abstractmethod
import math


class Shape(ABC):
    @abstractmethod
    def calculate_area(self):
        """Compute and return the area of the shape."""
        pass


class Rectangle(Shape):
    def __init__(self, length=5, breadth=3):
        self.length = length
        self.breadth = breadth

    def calculate_area(self):
        return self.length * self.breadth


class Circle(Shape):
    def __init__(self, radius=4):
        self.radius = radius

    def calculate_area(self):
        return math.pi * self.radius ** 2


# Create objects and call methods
rect = Rectangle()
circle = Circle()

print(f"Area of Rectangle: {rect.calculate_area()}")
print(f"Area of Circle: {circle.calculate_area():.2f}")

# Using custom values
rect2 = Rectangle(10, 6)
circle2 = Circle(7)

print(f"Area of Rectangle (10 x 6): {rect2.calculate_area()}")
print(f"Area of Circle (r = 7): {circle2.calculate_area():.2f}")
```
## Output
```
Area of Rectangle: 15
Area of Circle: 50.27
Area of Rectangle (10 x 6): 60
Area of Circle (r = 7): 153.94
```
## Result
The program prints the rectangle's area as 15 and the circle's area as 50.27, showing that the abstract method calculate_area() is implemented differently in each subclass.
