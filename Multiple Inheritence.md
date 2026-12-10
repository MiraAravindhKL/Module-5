# Arithmetic Operations Using Multiple Inheritance in Python

This Python program demonstrates **multiple inheritance** by performing addition, subtraction, and division using three classes.

## 🎯 Aim

To write a Python program to calculate addition, subtraction, and division using multiple inheritance.

## 🧠 Algorithm

1. Define a `Calculation1` class with a `Summation(a, b)` method.
2. Define a `Calculation2` class with a `Subtraction(a, b)` method.
3. Define a `Derived` class that inherits from both `Calculation1` and `Calculation2`.
4. Add a `Division(a, b)` method in the `Derived` class.
5. Get two numbers from the user.
6. Create an object of `Derived`, call all three methods, and display the results.
7. Check that the second number is not zero before performing division.

## 💻 Program
```python
class Calculation1:
    def Summation(self, a, b):
        return a + b


class Calculation2:
    def Subtraction(self, a, b):
        return a - b


class Derived(Calculation1, Calculation2):
    def Division(self, a, b):
        if b == 0:
            return None
        return a / b


a = float(input("Enter first number: "))
b = float(input("Enter second number: "))

obj = Derived()

print("Addition:", obj.Summation(a, b))
print("Subtraction:", obj.Subtraction(a, b))

if b == 0:
    print("Division: Cannot divide by zero")
else:
    print("Division:", obj.Division(a, b))
```

## Output Example
```text
Enter first number: 20
Enter second number: 5
Addition: 25.0
Subtraction: 15.0
Division: 4.0
```

## Result
Thus, the Python program demonstrating multiple inheritance to perform addition, subtraction, and division was executed successfully.
