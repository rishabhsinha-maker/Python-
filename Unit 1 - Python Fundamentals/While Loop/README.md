🐍 Python While Loop – Questions and Solutions

Unit 1 – Python Fundamentals

This section contains 10 Python programming questions based on While Loops.

---

🔹 Q1. Count Digits

Question: Write a Python program to count the total number of digits in a given number using a while loop.

n = abs(int(input("Enter a number: ")))
count = 0

while n > 0:
    count += 1
    n //= 10

if count == 0:
    count = 1

print("Number of digits:", count)

---

🔹 Q2. Sum of Digits

Question: Write a Python program to find the sum of all digits of a given number.

n = abs(int(input("Enter a number: ")))
total = 0

while n > 0:
    digit = n % 10
    total += digit
    n //= 10

print("Sum of digits:", total)

---

🔹 Q3. Reverse a Number

Question: Write a Python program to reverse a given number using a while loop.

n = int(input("Enter a number: "))
num = abs(n)
reverse = 0

while num > 0:
    digit = num % 10
    reverse = reverse * 10 + digit
    num //= 10

if n < 0:
    reverse = -reverse

print("Reversed number:", reverse)

---

🔹 Q4. Palindrome Number

Question: Write a Python program to check whether a given number is a palindrome or not.

n = int(input("Enter a number: "))
num = n
reverse = 0

if n < 0:
    print("Not a Palindrome")
else:
    while num > 0:
        digit = num % 10
        reverse = reverse * 10 + digit
        num //= 10

    if n == reverse:
        print("Palindrome")
    else:
        print("Not a Palindrome")

---

🔹 Q5. Factors Using While Loop

Question: Write a Python program to print all factors of a given number using a while loop.

n = int(input("Enter a number: "))
i = 1

if n <= 0:
    print("Enter a positive number")
else:
    while i <= n:
        if n % i == 0:
            print(i)
        i += 1

---

🔹 Q6. Largest Digit

Question: Write a Python program to find the largest digit in a given number.

n = abs(int(input("Enter a number: ")))
largest = 0

while n > 0:
    digit = n % 10

    if digit > largest:
        largest = digit

    n //= 10

print("Largest digit:", largest)

---

🔹 Q7. Smallest Digit

Question: Write a Python program to find the smallest digit in a given number.

n = abs(int(input("Enter a number: ")))

if n == 0:
    smallest = 0
else:
    smallest = 9

while n > 0:
    digit = n % 10

    if digit < smallest:
        smallest = digit

    n //= 10

print("Smallest digit:", smallest)

---

🔹 Q8. Frequency of a Digit

Question: Write a Python program to count how many times a particular digit appears in a given number.

n = abs(int(input("Enter a number: ")))
d = int(input("Enter digit to find: "))
count = 0

if d < 0 or d > 9:
    print("Invalid digit")
else:
    if n == 0 and d == 0:
        count = 1

    while n > 0:
        digit = n % 10

        if digit == d:
            count += 1

        n //= 10

    print("Frequency:", count)

---

🔹 Q9. Repeated Sum of Digits

Question: Write a Python program to repeatedly calculate the sum of digits until a single-digit number is obtained.

n = abs(int(input("Enter a number: ")))

while n >= 10:
    total = 0

    while n > 0:
        total += n % 10
        n //= 10

    n = total

print("Single digit:", n)

---

🔹 Q10. Circular Shift of a Number

Question: Write a Python program to move the last digit of a number to the first position using a while loop.

n = int(input("Enter a number: "))

if n < 0:
    print("Enter a positive number")
elif n < 10:
    print("Circular shift:", n)
else:
    temp = n
    digits = 0

    while temp > 0:
        digits += 1
        temp //= 10

    last_digit = n % 10
    remaining = n // 10

    result = last_digit * (10 ** (digits - 1)) + remaining

    print("Circular shift:", result)

---

End of While Loop – Unit 1
