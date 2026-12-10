# Multilevel Inheritance Example in Python

This Python project demonstrates **Multilevel Inheritance** to collect and display a person's name, age, and location.

## 🎯 Aim

To write a Python program that uses multilevel inheritance to get and display a person's name, age, and location.

## 🧠 Algorithm

1. Define a `Parent` class with a constructor to initialize `name` and a `getName()` method.
2. Define a `Child` class that inherits from `Parent`. Use `super()` to initialize the name and add `age`.
3. Define a `Grandchild` class that inherits from `Child`. Use `super()` to initialize name and age, then add `location`.
4. Get the name, age, and location from the user.
5. Create an object of `Grandchild` and display all three details.

## Program
```python
class Parent:
    def __init__(self, name):
        self.name = name

    def getName(self):
        return self.name


class Child(Parent):
    def __init__(self, name, age):
        super().__init__(name)
        self.age = age

    def getAge(self):
        return self.age


class Grandchild(Child):
    def __init__(self, name, age, location):
        super().__init__(name, age)
        self.location = location

    def getLocation(self):
        return self.location


name = input("Enter name: ")
age = int(input("Enter age: "))
location = input("Enter location: ")

person = Grandchild(name, age, location)

print("\\nPerson Details")
print("Name:", person.getName())
print("Age:", person.getAge())
print("Location:", person.getLocation())
```

## Sample Output
```text
Enter name: Mira
Enter age: 18
Enter location: Chennai

Person Details
Name: Mira
Age: 18
Location: Chennai
```

## Result
Thus, the Python program demonstrating multilevel inheritance using the `Parent`, `Child`, and `Grandchild` classes was executed successfully.
