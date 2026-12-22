UNIT 4 – OBJECT-ORIENTED PROGRAMMING IN PYTHON

📌 Topic: Classes and Objects

Description: This section contains Python programming questions based on classes, objects, attributes, methods and object-oriented programming concepts.

---

🔹 QUESTION 1: Creating a Simple Class

Problem Statement: Write a Python program to create a simple class named Student and create an object of that class.

Python Code:

class Student:
    pass

s1 = Student()

print("Student object created successfully")

Output:

Student object created successfully

---

🔹 QUESTION 2: Adding Attributes to an Object

Problem Statement: Write a Python program to create a Student class and add name, age and course attributes to its object.

Python Code:

class Student:
    pass

s1 = Student()

s1.name = "Rahul"
s1.age = 19
s1.course = "B.Tech"

print("Name:", s1.name)
print("Age:", s1.age)
print("Course:", s1.course)

Output:

Name: Rahul
Age: 19
Course: B.Tech

---

🔹 QUESTION 3: Class with a Method

Problem Statement: Write a Python program to create a class with a method that displays a welcome message.

Python Code:

class Student:
    def display(self):
        print("Welcome to Python Programming")

s1 = Student()
s1.display()

Output:

Welcome to Python Programming

---

🔹 QUESTION 4: Understanding self

Problem Statement: Write a Python program to demonstrate the use of self in a class method.

Python Code:

class Student:
    def set_details(self, name, age):
        self.name = name
        self.age = age

    def display(self):
        print("Name:", self.name)
        print("Age:", self.age)

s1 = Student()
s1.set_details("Rahul", 19)
s1.display()

Output:

Name: Rahul
Age: 19

---

🔹 QUESTION 5: Equivalent Method Call

Problem Statement: Write a Python program to demonstrate two equivalent ways of calling an instance method.

Python Code:

class Student:
    def display(self):
        print("Hello Student")

s1 = Student()

s1.display()

Student.display(s1)

Output:

Hello Student
Hello Student

---

🔹 QUESTION 6: Using isinstance()

Problem Statement: Write a Python program to check whether an object belongs to a particular class using isinstance().

Python Code:

class Student:
    pass

s1 = Student()

print(isinstance(s1, Student))
print(isinstance(s1, int))

Output:

True
False

---

🔹 QUESTION 7: hasattr(), getattr(), and setattr()

Problem Statement: Write a Python program to demonstrate the use of hasattr(), getattr(), and setattr() functions.

Python Code:

class Student:
    pass

s1 = Student()

setattr(s1, "name", "Rahul")

print("Name:", getattr(s1, "name"))
print("Has name:", hasattr(s1, "name"))

Output:

Name: Rahul
Has name: True

---

🔹 QUESTION 8: Rectangle Area and Perimeter

Problem Statement: Write a Python program to create a Rectangle class and calculate its area and perimeter.

Python Code:

class Rectangle:
    def __init__(self, length, breadth):
        self.length = length
        self.breadth = breadth

    def area(self):
        return self.length * self.breadth

    def perimeter(self):
        return 2 * (self.length + self.breadth)

r1 = Rectangle(10, 5)

print("Area:", r1.area())
print("Perimeter:", r1.perimeter())

Output:

Area: 50
Perimeter: 30

---

END OF CLASSES AND OBJECTS

Unit 4 – Object-Oriented Programming in Python
