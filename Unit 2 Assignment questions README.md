UNIT 2 – DATA STRUCTURES IN PYTHON

📌 Topic: Unit 2 Assignment

Description: This assignment contains 10 Python programming questions based on Lists, Tuples, Sets, Strings and Dictionaries.

---

🔹 QUESTION 1: Length of a Tuple

Problem Statement: What is the output of "print(len(("apple", "banana", "cherry")))"?

Python Code:

fruits = ("apple", "banana", "cherry")

print(len(fruits))

Output:

3

---

🔹 QUESTION 2: Negative Indexing in a List

Problem Statement: What is the output of "print([10, 20, 30, 40][-2])"?

Python Code:

numbers = [10, 20, 30, 40]

print(numbers[-2])

Output:

30

---

🔹 QUESTION 3: List and Tuple Mutability

Problem Statement: State whether a list and a tuple behave the same way when you try to change an element after creation. Justify in one line.

Answer:

Lists are mutable, so their elements can be changed after creation, whereas tuples are immutable and cannot be modified after creation.

Python Code:

my_list = [10, 20, 30]
my_tuple = (10, 20, 30)

my_list[0] = 50

print("Updated List:", my_list)

print("Tuple:", my_tuple)

Output:

Updated List: [50, 20, 30]
Tuple: (10, 20, 30)

---

🔹 QUESTION 4: Set and Duplicate Elements

Problem Statement: What is the output of "print({1, 2, 2, 3, 3, 3})"?

Python Code:

numbers = {1, 2, 2, 3, 3, 3}

print(numbers)

Output:

{1, 2, 3}

Explanation: A set automatically removes duplicate elements. The order of elements in a set is not guaranteed.

---

🔹 QUESTION 5: Reverse a String Without Slicing

Problem Statement: Write a Python program to reverse a given string without using slicing ("[::-1]") or any built-in reverse function.

Python Code:

text = input("Enter a string: ")
reverse = ""

for char in text:
    reverse = char + reverse

print("Reversed String:", reverse)

---

🔹 QUESTION 6: Word Frequency Using Dictionary

Problem Statement: Write a Python program to count the frequency of each word in a given sentence using a dictionary.

Python Code:

sentence = input("Enter a sentence: ")

words = sentence.lower().split()
frequency = {}

for word in words:
    frequency[word] = frequency.get(word, 0) + 1

print("Word Frequency:")

for word, count in frequency.items():
    print(word, ":", count)

---

🔹 QUESTION 7: Remove Duplicate Elements from a List

Problem Statement: Write a Python program to remove duplicate elements from a list without using the "set()" function.

Python Code:

numbers = [10, 20, 10, 30, 20, 40, 30]

unique = []

for num in numbers:
    if num not in unique:
        unique.append(num)

print("Original List:", numbers)
print("List without duplicates:", unique)

---

🔹 QUESTION 8: Second Largest Element in a List

Problem Statement: Write a Python program to find the second largest element in a list without using the "sort()" or "max()" functions.

Python Code:

numbers = [10, 50, 30, 40, 20]

largest = None
second = None

for num in numbers:
    if largest is None or num > largest:
        second = largest
        largest = num

    elif num != largest and (second is None or num > second):
        second = num

if second is None:
    print("Second largest element does not exist")
else:
    print("Second Largest:", second)

---

🔹 QUESTION 9: Student Marks and Topper Using Dictionary

Problem Statement: Design a program that stores student names and their marks in a dictionary, finds the topper, and displays the result. Justify the approach used to find the topper.

Python Code:

students = {
    "Aman": 85,
    "Riya": 92,
    "Rahul": 78,
    "Priya": 95
}

topper = None
highest_marks = -1

for name, marks in students.items():
    if marks > highest_marks:
        highest_marks = marks
        topper = name

print("Student Marks:", students)
print("Topper:", topper)
print("Highest Marks:", highest_marks)

Output:

Student Marks: {'Aman': 85, 'Riya': 92, 'Rahul': 78, 'Priya': 95}
Topper: Priya
Highest Marks: 95

Justification: A dictionary stores student names as keys and marks as values. By traversing the dictionary once, we can find the highest marks and topper efficiently.

---

🔹 QUESTION 10: Paragraph Analysis

Problem Statement: Create a program that takes a paragraph as input and counts the number of vowels, consonants, digits, and spaces in it using suitable data structures. Analyze how the program's performance would be affected for a very large paragraph.

Python Code:

paragraph = input("Enter a paragraph: ")

counts = {
    "vowels": 0,
    "consonants": 0,
    "digits": 0,
    "spaces": 0
}

for char in paragraph:
    if char.lower() in "aeiou":
        counts["vowels"] += 1

    elif char.isalpha():
        counts["consonants"] += 1

    elif char.isdigit():
        counts["digits"] += 1

    elif char == " ":
        counts["spaces"] += 1

print("Vowels:", counts["vowels"])
print("Consonants:", counts["consonants"])
print("Digits:", counts["digits"])
print("Spaces:", counts["spaces"])

Performance Analysis:

The program takes O(n) time because it checks every character in the paragraph once. It uses O(1) extra space because the dictionary stores only four counters. For very large paragraphs, processing time increases with the number of characters.

---

END OF UNIT 2 ASSIGNMENT

Subject: Python – Data Structures in Python
