# Hierarchical Inheritance in Python

This Python project demonstrates **Hierarchical Inheritance** using a base class `Details` and two derived classes `Employee` and `Patient`. Both derived classes inherit the common details from the base class.

## 🎯 Aim

To write a Python program that uses **Hierarchical Inheritance** to input and display employee and patient details.

## 📘 Description

- **Base Class:** `Details`
  - Stores common attributes: `name` and `age`.
- **Derived Class 1:** `Employee`
  - Inherits from `Details`.
  - Adds `employee_id` and `department`.
- **Derived Class 2:** `Patient`
  - Inherits from `Details`.
  - Adds `patient_id` and `disease`.

## 🧠 Algorithm

1. Create a base class `Details` with a constructor to initialize name and age.
2. Create an `Employee` class that inherits from `Details` and stores employee ID and department.
3. Create a `Patient` class that inherits from `Details` and stores patient ID and disease.
4. Get input for employee and patient details.
5. Create objects of both derived classes and display their details.

## Program
```python
class Details:
    def __init__(self, name, age):
        self.name = name
        self.age = age


class Employee(Details):
    def __init__(self, name, age, employee_id, department):
        super().__init__(name, age)
        self.employee_id = employee_id
        self.department = department

    def getEmployeeDetails(self):
        print("\\nEmployee Details")
        print("Name:", self.name)
        print("Age:", self.age)
        print("Employee ID:", self.employee_id)
        print("Department:", self.department)


class Patient(Details):
    def __init__(self, name, age, patient_id, disease):
        super().__init__(name, age)
        self.patient_id = patient_id
        self.disease = disease

    def getPatientDetails(self):
        print("\\nPatient Details")
        print("Name:", self.name)
        print("Age:", self.age)
        print("Patient ID:", self.patient_id)
        print("Disease:", self.disease)


employee_name = input("Enter employee name: ")
employee_age = int(input("Enter employee age: "))
employee_id = input("Enter employee ID: ")
department = input("Enter department: ")

patient_name = input("\\nEnter patient name: ")
patient_age = int(input("Enter patient age: "))
patient_id = input("Enter patient ID: ")
disease = input("Enter disease: ")

employee = Employee(employee_name, employee_age, employee_id, department)
patient = Patient(patient_name, patient_age, patient_id, disease)

employee.getEmployeeDetails()
patient.getPatientDetails()
```

## Sample Output
```text
Enter employee name: Arun
Enter employee age: 30
Enter employee ID: E101
Enter department: HR

Enter patient name: Ravi
Enter patient age: 45
Enter patient ID: P201
Enter disease: Fever

Employee Details
Name: Arun
Age: 30
Employee ID: E101
Department: HR

Patient Details
Name: Ravi
Age: 45
Patient ID: P201
Disease: Fever
```

## Result
Thus, the Python program demonstrating hierarchical inheritance using the `Details`, `Employee`, and `Patient` classes was executed successfully.
