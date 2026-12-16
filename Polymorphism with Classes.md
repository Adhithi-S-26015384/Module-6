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
      # Class 1: Beans
      class Beans:
          def type(self):
              print("Vegetable")
      
          def color(self):
              print("Green")
      
      # Class 2: Mango
      class Mango:
          def type(self):
              print("Fruit")
      
          def color(self):
              print("Yellow")
      
      # Generic function using polymorphism
      def func(obj):
          obj.type()
          obj.color()
      
      # Create objects
      obj_beans = Beans()
      obj_mango = Mango()
      
      print("Beans:")
      func(obj_beans)
      
      print("\nMango:")
      func(obj_mango)
## Output
      Beans:
      Vegetable
      Green
      
      Mango:
      Fruit
      Yellow
## Result
The Python program demonstrating polymorphism using the Beans and Mango classes and a generic function was written and executed successfully, and the output was verified.
