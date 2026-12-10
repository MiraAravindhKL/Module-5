# Constructors in Python: Welcome Message with Student Name

## 🎯 Aim
To write a Python program that creates a **Student** class with a **default (non-parameterized) constructor** and displays a welcome message with the student's name.

## 🧠 Algorithm
1. Accept the student's name from the user.
2. Define a class named `Student`.
3. Define a non-parameterized constructor `__init__()` and initialize the instance variable `self.a`.
4. Define a method `show()` to print the constructor message and welcome message.
5. Create an object of `Student` and call `show()`.

## 🧾 Program
```python
name = input("Enter student name: ")

class Student:
    def __init__(self):
        self.a = name

    def show(self):
        print("This is non-parameterized constructor")
        print("Welcome", self.a)

student = Student()
student.show()
```

## Output
```text
Enter student name: Mira
This is non-parameterized constructor
Welcome Mira
```

## Result
Thus, the Python program using a non-parameterized constructor to display a welcome message with the student's name was executed successfully.
