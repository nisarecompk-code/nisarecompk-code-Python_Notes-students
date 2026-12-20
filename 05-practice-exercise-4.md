# Practice Exercise 4
Solution 1 - Print all odd numbers from 1 to 20





    for number in range(1, 21, 2):
        print(number)


Solution 2 - Print the table of 57
    for i in range(1, 11):
         print(57, "x", i, "=", 57 * i)


Solution 3 - Print multiples of 3 from 1 to 50, skipping 15
    for number in range(3, 51, 3):
         if number == 15:
               continue

         print(number)


Solution 4 - Find the first number divisible by both inputs
    a = int(input("Enter the first integer: "))
    b = int(input("Enter the second integer: "))


    for number in range(1, 1001):
        if number % a == 0 and number % b == 0:
               print("First number divisible by both:", number)
               break




Python : Part 5
