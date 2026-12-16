# 🐍 Python OOP: Encapsulation with Private Members

## 🎯 AIM

To implement **Encapsulation** in Python by defining a class `Rectangle` with **private member variables** `__length` and `__breadth`.

---

## 🧠 ALGORITHM

1. **Define the Class**:
   - Create a class `Rectangle` with two private attributes: `__length` and `__breadth`.

2. **Initialize Variables**:
   - Use the `__init__()` constructor to set initial values for `__length` and `__breadth`.

3. **Print Values**:
   - Display the private variables from within the class to demonstrate access.

4. **Instantiate the Object**:
   - Create an object of the `Rectangle` class to trigger the constructor.

---

## 💻 Program
      class Rectangle:
          def __init__(self, length, breadth):
              # Private member variables
              self.__length = length
              self.__breadth = breadth
      
              # Accessing private variables from inside the class
              print("Length of the rectangle:", self.__length)
              print("Breadth of the rectangle:", self.__breadth)
      
      # Create an object (constructor is called automatically)
      rect = Rectangle(10, 5)
      
      # Trying to access private variables from outside the class
      try:
          print(rect.__length)
      except AttributeError as e:
          print("\nError accessing from outside:", e)
      
      # Accessing using name mangling (not recommended)
      print("Using name mangling:", rect._Rectangle__length)
## Output
      Length of the rectangle: 10
      Breadth of the rectangle: 5
      
      Error accessing from outside: 'Rectangle' object has no attribute '__length'
      Using name mangling: 10
## Result
The Python program to implement encapsulation using a Rectangle class with private variables __length and __breadth was written and executed successfully, and the output was verified.
