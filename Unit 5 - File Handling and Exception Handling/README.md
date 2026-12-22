UNIT 5 – FILE HANDLING AND EXCEPTION HANDLING

📌 Python Programming Questions and Solutions

Description: This section contains 10 programming questions based on File Handling, File Modes, Text Files, CSV Files, Exception Handling and Safe File Operations.

---

🔹 QUESTION 1: Creating and Writing to a File

Problem Statement: Write a Python program to create a file named "students.txt" and write three student names into it using the "write()" method.

Python Code:

with open("students.txt", "w") as file:
    file.write("Rahul\n")
    file.write("Priya\n")
    file.write("Aman\n")

print("Data written successfully")

Output:

Data written successfully

---

🔹 QUESTION 2: Reading a File Using Different Methods

Problem Statement: Write a Python program to read a text file using the "read()", "readline()" and "readlines()" methods.

Python Code:

with open("students.txt", "r") as file:
    print("Using read():")
    print(file.read())

with open("students.txt", "r") as file:
    print("Using readline():")
    print(file.readline())

with open("students.txt", "r") as file:
    print("Using readlines():")
    print(file.readlines())

Output:

Using read():
Rahul
Priya
Aman

Using readline():
Rahul

Using readlines():
['Rahul\n', 'Priya\n', 'Aman\n']

---

🔹 QUESTION 3: Demonstrating File Modes

Problem Statement: Write a Python program to demonstrate the difference between write mode ("w") and append mode ("a").

Python Code:

with open("data.txt", "w") as file:
    file.write("First Line\n")

with open("data.txt", "a") as file:
    file.write("Second Line\n")

with open("data.txt", "r") as file:
    print(file.read())

Output:

First Line
Second Line

Explanation: Write mode replaces existing content, whereas append mode adds new content at the end of the file.

---

🔹 QUESTION 4: Counting Lines, Words and Characters

Problem Statement: Write a Python program to count the total number of lines, words and characters in a text file.

Python Code:

lines = 0
words = 0
chars = 0

with open("students.txt", "r") as file:
    for line in file:
        lines += 1
        words += len(line.split())
        chars += len(line)

print("Lines:", lines)
print("Words:", words)
print("Characters:", chars)

Output:

Lines: 3
Words: 3
Characters: 18

---

🔹 QUESTION 5: Writing and Reading CSV Files

Problem Statement: Write a Python program to store student names and marks in a CSV file using "csv.writer()" and read the data using "csv.reader()".

Python Code:

import csv

students = [
    ["Name", "Marks"],
    ["Rahul", 85],
    ["Priya", 92],
    ["Aman", 78]
]

with open("students.csv", "w", newline="") as file:
    writer = csv.writer(file)
    writer.writerows(students)

with open("students.csv", "r") as file:
    reader = csv.reader(file)

    for row in reader:
        print(row)

Output:

['Name', 'Marks']
['Rahul', '85']
['Priya', '92']
['Aman', '78']

---

🔹 QUESTION 6: Finding the Topper Using DictReader

Problem Statement: Write a Python program to read student records from a CSV file and find the student with the highest marks using "csv.DictReader()".

Python Code:

import csv

topper_name = ""
highest = -1

with open("students.csv", "r") as file:
    reader = csv.DictReader(file)

    for row in reader:
        marks = int(row["Marks"])

        if marks > highest:
            highest = marks
            topper_name = row["Name"]

print("Topper:", topper_name)
print("Highest Marks:", highest)

Output:

Topper: Priya
Highest Marks: 92

---

🔹 QUESTION 7: Exception Handling Using try-except-else-finally

Problem Statement: Write a Python program to divide two numbers using try-except-else-finally blocks.

Python Code:

try:
    a = int(input("Enter first number: "))
    b = int(input("Enter second number: "))

    result = a / b

except ZeroDivisionError:
    print("Cannot divide by zero")

except ValueError:
    print("Please enter valid numbers")

else:
    print("Result:", result)

finally:
    print("Program execution completed")

Sample Output:

Enter first number: 10
Enter second number: 2
Result: 5.0
Program execution completed

---

🔹 QUESTION 8: Handling Multiple Exceptions

Problem Statement: Write a Python program to handle ValueError and ZeroDivisionError using separate except blocks.

Python Code:

try:
    a = int(input("Enter first number: "))
    b = int(input("Enter second number: "))

    print("Result:", a / b)

except ValueError:
    print("Please enter whole numbers only")

except ZeroDivisionError:
    print("Second number cannot be zero")

Sample Output:

Enter first number: 10
Enter second number: 0
Second number cannot be zero

---

🔹 QUESTION 9: Creating a Custom Exception

Problem Statement: Write a Python program to create a custom exception named "InvalidMarksError" that checks whether marks are between 0 and 100.

Python Code:

class InvalidMarksError(Exception):
    pass

def set_marks(marks):
    if marks < 0 or marks > 100:
        raise InvalidMarksError("Marks must be between 0 and 100")

    return marks

try:
    marks = int(input("Enter marks: "))
    print("Valid Marks:", set_marks(marks))

except InvalidMarksError as e:
    print("Error:", e)

except ValueError:
    print("Please enter a valid number")

Sample Output:

Enter marks: 150
Error: Marks must be between 0 and 100

---

🔹 QUESTION 10: Safe File Operations

Problem Statement: Write a Python program to safely read a file and handle FileNotFoundError and PermissionError exceptions.

Python Code:

try:
    with open("students.txt", "r") as file:
        for line in file:
            print(line.strip())

except FileNotFoundError:
    print("File does not exist")

except PermissionError:
    print("Permission denied")

except OSError as e:
    print("File error:", e)

Sample Output:

Rahul
Priya
Aman

---

END OF UNIT 5

Subject: Python – File Handling and Exception Handling
