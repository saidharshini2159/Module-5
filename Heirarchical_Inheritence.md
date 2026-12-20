# Hierarchical Inheritance in Python

This Python project demonstrates **Hierarchical Inheritance** using a base class `Details` and two derived classes `Employee` and `Patient`. The program collects and displays details for both employees and patients.

## 🎯 Aim

To write a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details.

## 📘 Description

- **Base Class:** `Details`
  - Stores common attributes: `name`, `age`
  - Provides methods: `getName()`, `getAge()`

- **Derived Class 1:** `Employee`
  - Inherits from `Details`
  - Adds: `employee_id`, `department`
  - Method: `getEmployeeDetails()`

- **Derived Class 2:** `Patient`
  - Inherits from `Details`
  - Adds: `patient_id`, `disease`
  - Method: `getPatientDetails()`

## 🧠 Algorithm

1. Create base class `Details` with common attributes.
2. Create `Employee` class extending `Details`, adding employee-specific data.
3. Create `Patient` class extending `Details`, adding patient-specific data.
4. Get user input for employee and patient data.
5. Display collected information using class methods.

## Program
```
class Person:
    def get_details(self):
        self.name = input("Enter Name: ")
        self.age = int(input("Enter Age: "))

    def display_details(self):
        print("Name:", self.name)
        print("Age:", self.age)


class Employee(Person):
    def get_employee(self):
        self.get_details()
        self.salary = float(input("Enter Salary: "))

    def display_employee(self):
        print("\nEmployee Details:")
        self.display_details()
        print("Salary:", self.salary)


class Patient(Person):
    def get_patient(self):
        self.get_details()
        self.disease = input("Enter Disease: ")

    def display_patient(self):
        print("\nPatient Details:")
        self.display_details()
        print("Disease:", self.disease)


e = Employee()
p = Patient()

e.get_employee()
p.get_patient()

e.display_employee()
p.display_patient()
```
## Sample Output
```
Enter Name: Arun
Enter Age: 25
Enter Salary: 30000
Enter Name: Ravi
Enter Age: 40
Enter Disease: Fever

Employee Details:
Name: Arun
Age: 25
Salary: 30000.0

Patient Details:
Name: Ravi
Age: 40
Disease: Fever
```
## Result
Thus, the Python program to demonstrate Hierarchical Inheritance using Employee and Patient classes was successfully written and executed.
