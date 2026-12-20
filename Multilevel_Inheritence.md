# Multilevel Inheritance Example in Python

This Python project demonstrates the concept of **Multilevel Inheritance** to collect and display the **name**, **age**, and **location** of a person.

## 🎯 Aim

To write a Python program that uses multilevel inheritance to get and display a person’s name, age, and location.

## 🧠 Algorithm

1. **Parent Class**  
   - `__init__(name)` initializes the `name` attribute.  
   - `getName()` returns the `name`.

2. **Child Class (inherits Parent)**  
   - `__init__(name, age)` initializes `name` using `super()` and adds `age`.  
   - `getAge()` returns the `age`.

3. **Grandchild Class (inherits Child)**  
   - `__init__(name, age, location)` initializes `name` and `age` using `super()` and adds `location`.  
   - `getLocation()` returns the `location`.

4. **Input & Output**  
   - Take user input for name, age, and location.  
   - Create an instance of `Grandchild`.  
   - Print all details using class methods.

## Program
```
class Person:
    def get_name(self):
        self.name = input("Enter Name: ")

    def display_name(self):
        print("Name:", self.name)


class Age(Person):
    def get_age(self):
        self.age = int(input("Enter Age: "))

    def display_age(self):
        print("Age:", self.age)


class Location(Age):
    def get_location(self):
        self.location = input("Enter Location: ")

    def display_location(self):
        print("Location:", self.location)


obj = Location()

obj.get_name()
obj.get_age()
obj.get_location()

print("\nPerson Details:")
obj.display_name()
obj.display_age()
obj.display_location()
```

## Sample Output
```
Enter Name: Arun
Enter Age: 25
Enter Location: Chennai

Person Details:
Name: Arun
Age: 25
Location: Chennai
```
## Result
Thus, the Python program to demonstrate Multilevel Inheritance by getting and displaying a person's name, age, and location was successfully written and executed.
