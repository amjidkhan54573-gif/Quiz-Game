# Quiz-Game



print("Welcome to The Quiz Game 🎮")

score = 0

print ("\nQ1: What is the capital of Pakistan?")
print("a) Karachi")
print("b) islamabad")
print("c) Peshawar")

answer = input("Your Answer = ")

if answer not in ["a", "b", "c"]:
    print("❌ Invalid input! Only a, b, c allowed")
elif answer == "b":
    print("Correct ✅")
    score += 1
else:
    print("Wrong ❌")


print("\nQ2: 2 + 2 = ?")
print("a) 3")
print("b) 5")
print("c) 4")

answer = input("Your Answer = ")

if answer not in ["a", "b", "c"]:
    print("❌ Invalid input! Only a, b, c allowed")
elif answer == "c":
    print("Correct ✅")
    score += 1
else:
    print("Wrong ❌")

print("\nQ3: Python is a ___?")
print("a) Language")
print("b) Snake")
print("c) Car")

answer = input("Your Answer = ")

if answer not in ["a", "b", "c"]:
    print("❌ Invalid input! Only a, b, c allowed")
elif answer == "a":
    print("Correct ✅")
    score += 1
else:
    print("Wrong ❌")

print("\nYour Final score is", score)




   


