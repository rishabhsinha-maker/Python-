🐍 Python Conditional Statements

Unit 1 – Python Fundamentals

This section contains 10 Python programming questions based on conditional statements ("if", "elif", and "else").

---

🔹 Q1. Age Group Categorization

Question: Write a Python program to categorize a person based on their age.

age = int(input("Enter your age: "))

if age < 0:
    print("Invalid age")
elif age <= 12:
    print("Child")
elif age <= 19:
    print("Teenager")
elif age <= 59:
    print("Adult")
else:
    print("Senior Citizen")

---

🔹 Q2. Movie Ticket Pricing

Question: Write a Python program to calculate movie ticket prices based on age.

age = int(input("Enter your age: "))

if age < 0:
    print("Invalid age")
elif age <= 12:
    print("Ticket Price: Rs. 100")
elif age <= 18:
    print("Ticket Price: Rs. 150")
else:
    print("Ticket Price: Rs. 200")

---

🔹 Q3. Grade Calculator

Question: Write a Python program to calculate grades based on marks.

marks = float(input("Enter your marks: "))

if marks < 0 or marks > 100:
    print("Invalid marks")
elif marks >= 90:
    print("Grade A")
elif marks >= 80:
    print("Grade B")
elif marks >= 70:
    print("Grade C")
elif marks >= 60:
    print("Grade D")
elif marks >= 40:
    print("Grade E")
else:
    print("Fail")

---

🔹 Q4. Fruit Ripeness Checker

Question: Write a Python program to check fruit ripeness based on color.

color = input("Enter fruit color: ").lower()

if color == "green":
    print("Fruit is unripe")
elif color == "yellow":
    print("Fruit is ripe")
elif color == "brown":
    print("Fruit is overripe")
else:
    print("Unknown fruit color")

---

🔹 Q5. Weather Activity Suggestion

Question: Write a Python program to suggest activities based on weather.

weather = input("Enter weather: ").lower()

if weather == "sunny":
    print("Go for a picnic")
elif weather == "rainy":
    print("Stay indoors and read a book")
elif weather == "cloudy":
    print("Go for a walk")
elif weather == "snowy":
    print("Enjoy indoor activities")
else:
    print("Unknown weather condition")

---

🔹 Q6. Transportation Mode Selection

Question: Write a Python program to suggest transportation based on distance.

distance = float(input("Enter distance in km: "))

if distance < 0:
    print("Invalid distance")
elif distance <= 2:
    print("Walk")
elif distance <= 10:
    print("Use a Bicycle")
elif distance <= 50:
    print("Use a Bus")
else:
    print("Use a Train")

---

🔹 Q7. Coffee Customization

Question: Write a Python program to customize coffee based on user preferences.

coffee = input("Choose coffee (espresso/latte/cappuccino): ").lower()
size = input("Choose size (small/medium/large): ").lower()

if coffee == "espresso":
    print("Espresso selected")
elif coffee == "latte":
    print("Latte selected")
elif coffee == "cappuccino":
    print("Cappuccino selected")
else:
    print("Invalid coffee choice")

if size == "small":
    print("Small size selected")
elif size == "medium":
    print("Medium size selected")
elif size == "large":
    print("Large size selected")
else:
    print("Invalid size")

if coffee in ["espresso", "latte", "cappuccino"] and size in ["small", "medium", "large"]:
    print("Your coffee order is confirmed!")

---

🔹 Q8. Password Strength Checker

Question: Write a Python program to check password strength.

password = input("Enter your password: ")

if len(password) < 6:
    print("Weak Password")
elif len(password) < 10:
    print("Medium Password")
elif any(c.isupper() for c in password) and any(c.isdigit() for c in password) and any(not c.isalnum() for c in password):
    print("Strong Password")
else:
    print("Medium Password")

---

🔹 Q9. Leap Year Checker

Question: Write a Python program to check whether a year is a leap year.

year = int(input("Enter a year: "))

if year <= 0:
    print("Invalid year")
elif year % 400 == 0 or (year % 4 == 0 and year % 100 != 0):
    print("Leap Year")
else:
    print("Not a Leap Year")

---

🔹 Q10. Pet Food Recommendation

Question: Write a Python program to recommend pet food based on the type of pet.

pet = input("Enter your pet (dog/cat/rabbit/bird): ").lower()

if pet == "dog":
    print("Recommended Food: Dog Food")
elif pet == "cat":
    print("Recommended Food: Cat Food")
elif pet == "rabbit":
    print("Recommended Food: Hay and Vegetables")
elif pet == "bird":
    print("Recommended Food: Seeds and Grains")
else:
    print("Unknown Pet")

---

End of Conditional Statements – Unit 1
