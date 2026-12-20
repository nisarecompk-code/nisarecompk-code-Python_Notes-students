# 5. Conditional Statements
Conditional statements run code based on whether a condition is True or False .
if

    age = 20


    if age >= 18:
         print("You are an adult.")
         print("You can vote.")


A colon : is required after the condition. Code inside the block is indented
using four spaces.

    print("End of code")


A non-indented statement is outside the if block, so it runs in every case.
if-else

    age = 17


    if age >= 18:
        print("You can drive.")
    else:
        print("You cannot drive.")


if-elif-else
Use elif when there are multiple conditions:

    age = int(input("Enter your age: "))





    if age > 90:
        print("You are over the allowed age.")
    elif age >= 18:
         print("You can drive.")
    else:
        print("You cannot drive.")


Python checks conditions from top to bottom and runs only the first matching
block.

Combining conditions
    age = 25


    if age >= 18 and age <= 90:
        print("You are within the allowed age range.")
    else:
        print("You are outside the allowed age range.")


Python also supports chained comparisons:

    if 18 <= age <= 90:
         print("You are within the allowed age range.")
