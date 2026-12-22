🐍 Python For Loop – Questions and Solutions

Unit 1 – Python Fundamentals

This section contains 10 Python programming questions based on For Loops.

---

🔹 Q1. Sum of Even Numbers

Question: Write a Python program to find the sum of all even numbers between 1 and n.

n = int(input("Enter n: "))
total = 0

for i in range(1, n + 1):
    if i % 2 == 0:
        total += i

print("Sum of even numbers:", total)

---

🔹 Q2. Sum of Numbers Divisible by 3

Question: Write a Python program to find the sum of all numbers between 1 and n that are divisible by 3.

n = int(input("Enter n: "))
total = 0

for i in range(1, n + 1):
    if i % 3 == 0:
        total += i

print("Sum:", total)

---

🔹 Q3. Numbers Divisible by Both 3 and 5

Question: Write a Python program to print all numbers between 1 and n that are divisible by both 3 and 5.

n = int(input("Enter n: "))

for i in range(1, n + 1):
    if i % 3 == 0 and i % 5 == 0:
        print(i)

---

🔹 Q4. Prime Numbers Between 1 and n

Question: Write a Python program to print all prime numbers between 1 and n.

n = int(input("Enter n: "))

for num in range(2, n + 1):
    prime = True

    for i in range(2, int(num ** 0.5) + 1):
        if num % i == 0:
            prime = False
            break

    if prime:
        print(num)

---

🔹 Q5. Sum of Prime Numbers

Question: Write a Python program to find the sum of prime numbers between 1 and n.

n = int(input("Enter n: "))
total = 0

for num in range(2, n + 1):
    prime = True

    for i in range(2, int(num ** 0.5) + 1):
        if num % i == 0:
            prime = False
            break

    if prime:
        total += num

print("Sum of prime numbers:", total)

---

🔹 Q6. Factors of a Number

Question: Write a Python program to print all factors of a given number.

n = int(input("Enter a number: "))

if n <= 0:
    print("Enter a positive number")
else:
    for i in range(1, n + 1):
        if n % i == 0:
            print(i)

---

🔹 Q7. Perfect Number Checker

Question: Write a Python program to check whether a given number is a perfect number.

n = int(input("Enter a number: "))
total = 0

for i in range(1, n):
    if n > 0 and n % i == 0:
        total += i

if n > 0 and total == n:
    print("Perfect Number")
else:
    print("Not a Perfect Number")

---

🔹 Q8. Factorial Using For Loop

Question: Write a Python program to calculate the factorial of a number using a for loop.

n = int(input("Enter a number: "))
fact = 1

if n < 0:
    print("Factorial is not defined")
else:
    for i in range(1, n + 1):
        fact *= i

    print("Factorial:", fact)

---

🔹 Q9. Multiplication Table

Question: Write a Python program to print the multiplication table of a given number from 1 to 10.

n = int(input("Enter a number: "))

for i in range(1, 11):
    print(n, "x", i, "=", n * i)

---

🔹 Q10. Second Largest Number

Question: Write a Python program to find the second largest number among n input numbers without sorting.

n = int(input("How many numbers? "))

largest = None
second = None

for i in range(n):
    num = int(input("Enter number: "))

    if largest is None or num > largest:
        second = largest
        largest = num
    elif num != largest and (second is None or num > second):
        second = num

if second is None:
    print("Second largest number does not exist")
else:
    print("Second largest:", second)

---

End of For Loop – Unit 1
