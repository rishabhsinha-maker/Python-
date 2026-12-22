UNIT 2 – DATA STRUCTURES IN PYTHON

📌 Topic: Lists and Tuples

Description: This section contains 10 Python programming questions based on Lists and Tuples, along with their solutions.

---

🔹 QUESTION 1: Creating and Measuring a List

Problem Statement: Create a list of numbers and find its length using Python.

Python Code:

numbers = [10, 20, 30, 40, 50]

print("List:", numbers)
print("Length of list:", len(numbers))

---

🔹 QUESTION 2: Replacing a List Element

Problem Statement: Write a Python program to replace an element at a given index in a list.

Python Code:

numbers = [10, 20, 30, 40, 50]

print("Original List:", numbers)

index = int(input("Enter index to replace: "))
value = int(input("Enter new value: "))

if 0 <= index < len(numbers):
    numbers[index] = value
    print("Updated List:", numbers)
else:
    print("Invalid index")

---

🔹 QUESTION 3: Checking Membership in a List

Problem Statement: Write a Python program to check whether a given element exists in a list.

Python Code:

numbers = [10, 20, 30, 40, 50]

value = int(input("Enter a number to search: "))

if value in numbers:
    print("Element found in the list")
else:
    print("Element not found in the list")

---

🔹 QUESTION 4: Tuple Immutability

Problem Statement: Write a Python program to demonstrate that tuples are immutable.

Python Code:

my_tuple = (10, 20, 30, 40)

print("Original Tuple:", my_tuple)

try:
    my_tuple[1] = 50
except TypeError:
    print("Tuple cannot be modified")

---

🔹 QUESTION 5: Tuple Unpacking

Problem Statement: Write a Python program to unpack tuple elements into separate variables.

Python Code:

student = ("Student", 19, "B.Tech")

name, age, course = student

print("Name:", name)
print("Age:", age)
print("Course:", course)

---

🔹 QUESTION 6: Sum of List Elements

Problem Statement: Write a Python program to calculate the sum of all elements in a list.

Python Code:

numbers = [10, 20, 30, 40, 50]

total = sum(numbers)

print("List:", numbers)
print("Sum of elements:", total)

---

🔹 QUESTION 7: Point Coordinates Using a Tuple

Problem Statement: Write a Python program to store and display the coordinates of a point using a tuple.

Python Code:

point = (5, 10)

x, y = point

print("Point Coordinates:", point)
print("X-coordinate:", x)
print("Y-coordinate:", y)

---

🔹 QUESTION 8: Converting Between List and Tuple

Problem Statement: Write a Python program to convert a list into a tuple and a tuple into a list.

Python Code:

my_list = [10, 20, 30, 40]

my_tuple = tuple(my_list)

print("Tuple:", my_tuple)

new_list = list(my_tuple)

print("List:", new_list)

---

🔹 QUESTION 9: Searching for a Value in a List

Problem Statement: Write a Python program to search for an element in a list and display its index position.

Python Code:

numbers = [10, 20, 30, 40, 50]

value = int(input("Enter number to search: "))

if value in numbers:
    position = numbers.index(value)
    print("Element found at index:", position)
else:
    print("Element not found")

---

🔹 QUESTION 10: List vs Tuple Speed

Problem Statement: Write a Python program to compare the access speed of a list and a tuple using the timeit module.

Python Code:

import timeit

my_list = list(range(1000))
my_tuple = tuple(range(1000))

list_time = timeit.timeit(
    lambda: my_list[500],
    number=1000000
)

tuple_time = timeit.timeit(
    lambda: my_tuple[500],
    number=1000000
)

print("List Access Time:", list_time)
print("Tuple Access Time:", tuple_time)

if list_time < tuple_time:
    print("List was faster in this test")
else:
    print("Tuple was faster in this test")

Note: Execution times may vary depending on the computer and Python environment.

---

END OF LISTS AND TUPLES

Unit 2 – Data Structures in Python
