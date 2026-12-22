UNIT 3 – FUNCTIONS AND MODULAR PROGRAMMING

📌 Topic: Python Functions

Description: This section contains 10 Python programming questions based on functions, parameters, lambda functions, generators and recursion.

---

🔹 QUESTION 1: Basic Function Syntax

Problem Statement: Write a Python program to create a function that takes two numbers and displays their sum.

Python Code:

def add_numbers(a, b):
    result = a + b
    print("Sum:", result)

add_numbers(10, 20)

Output:

Sum: 30

---

🔹 QUESTION 2: Function with Multiple Parameters

Problem Statement: Write a Python function that accepts multiple parameters and calculates the total marks and average of a student.

Python Code:

def calculate_marks(name, m1, m2, m3):
    total = m1 + m2 + m3
    average = total / 3

    print("Student Name:", name)
    print("Total Marks:", total)
    print("Average:", average)

calculate_marks("Rahul", 85, 90, 95)

Output:

Student Name: Rahul
Total Marks: 270
Average: 90.0

---

🔹 QUESTION 3: Polymorphism in Functions

Problem Statement: Write a Python program to demonstrate polymorphism by creating a function that works with different data types.

Python Code:

def display(value):
    print("Value:", value)
    print("Type:", type(value).__name__)

display(100)
display("Python")
display(10.5)

Output:

Value: 100
Type: int
Value: Python
Type: str
Value: 10.5
Type: float

---

🔹 QUESTION 4: Function Returning Multiple Values

Problem Statement: Write a Python function that accepts two numbers and returns their sum, difference and product.

Python Code:

def calculate(a, b):
    total = a + b
    difference = a - b
    product = a * b

    return total, difference, product

s, d, p = calculate(20, 10)

print("Sum:", s)
print("Difference:", d)
print("Product:", p)

Output:

Sum: 30
Difference: 10
Product: 200

---

🔹 QUESTION 5: Default Parameter Value

Problem Statement: Write a Python function that uses a default parameter value to greet a person.

Python Code:

def greet(name="Student"):
    print("Hello,", name)

greet()
greet("Rahul")

Output:

Hello, Student
Hello, Rahul

---

🔹 QUESTION 6: Lambda Function

Problem Statement: Write a Python program using a lambda function to calculate the square of a number.

Python Code:

square = lambda n: n * n

num = int(input("Enter a number: "))

print("Square:", square(num))

Sample Output:

Enter a number: 5
Square: 25

---

🔹 QUESTION 7: Function with *args

Problem Statement: Write a Python function using *args to accept any number of values and calculate their sum.

Python Code:

def calculate_sum(*args):
    total = 0

    for num in args:
        total += num

    return total

print("Sum:", calculate_sum(10, 20, 30, 40))

Output:

Sum: 100

---

🔹 QUESTION 8: Function with **kwargs

Problem Statement: Write a Python function using **kwargs to accept and display multiple keyword arguments.

Python Code:

def student_details(**kwargs):
    for key, value in kwargs.items():
        print(key, ":", value)

student_details(
    name="Rahul",
    age=19,
    course="B.Tech",
    college="Rungta"
)

Output:

name : Rahul
age : 19
course : B.Tech
college : Rungta

---

🔹 QUESTION 9: Generator Function with yield

Problem Statement: Write a Python generator function using yield to generate numbers from 1 to n.

Python Code:

def generate_numbers(n):
    for i in range(1, n + 1):
        yield i

n = int(input("Enter n: "))

for num in generate_numbers(n):
    print(num)

Sample Output:

Enter n: 5
1
2
3
4
5

---

🔹 QUESTION 10: Recursive Function

Problem Statement: Write a recursive function to calculate the factorial of a given number.

Python Code:

def factorial(n):
    if n == 0 or n == 1:
        return 1
    else:
        return n * factorial(n - 1)

num = int(input("Enter a number: "))

if num < 0:
    print("Factorial is not defined")
else:
    print("Factorial:", factorial(num))

Sample Output:

Enter a number: 5
Factorial: 120

---

END OF UNIT 3

Subject: Python – Functions and Modular Programming
