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
      from abc import ABC, abstractmethod
      import math
      
      # Abstract class
      class Shape(ABC):
          @abstractmethod
          def calculate_area(self):
              pass
      
      # Subclass 1: Rectangle
      class Rectangle(Shape):
          def __init__(self, length=5, breadth=3):
              self.length = length
              self.breadth = breadth
      
          def calculate_area(self):
              return self.length * self.breadth
      
      # Subclass 2: Circle
      class Circle(Shape):
          def __init__(self, radius=4):
              self.radius = radius
      
          def calculate_area(self):
              return math.pi * self.radius ** 2
      
      # Create objects with default values
      rect = Rectangle()
      circ = Circle()
      
      print("Rectangle (length =", rect.length, ", breadth =", rect.breadth, ")")
      print("Area of Rectangle:", rect.calculate_area())
      
      print("\nCircle (radius =", circ.radius, ")")
      print("Area of Circle:", round(circ.calculate_area(), 2))
      
      # Create objects with custom values
      rect2 = Rectangle(10, 6)
      circ2 = Circle(7)
      
      print("\nRectangle (length = 10, breadth = 6)")
      print("Area of Rectangle:", rect2.calculate_area())
      
      print("\nCircle (radius = 7)")
      print("Area of Circle:", round(circ2.calculate_area(), 2))
## Output
      Rectangle (length = 5 , breadth = 3 )
      Area of Rectangle: 15
      
      Circle (radius = 4 )
      Area of Circle: 50.27
      
      Rectangle (length = 10, breadth = 6)
      Area of Rectangle: 60
      
      Circle (radius = 7)
      Area of Circle: 153.94
## Result
The Python program to create an abstract class Shape and implement calculate_area() in the Rectangle and Circle subclasses was written and executed successfully, and the output was verified.
