# 3. for Loop
A for loop repeats code for every value in a sequence.

    for item in range(5):
        print(item)


Output:





Print numbers from 1 to 5
    for i in range(1, 6):
        print(i)


Print even numbers from 2 to 10
Use a step of 2 :





    for i in range(2, 11, 2):
        print(i)


Output:





Alternatively, use a condition:

    for i in range(2, 11):
           if i % 2 == 0:
                print(i)


Use a for loop when the number of repetitions is known. Use a while loop
when repetition depends mainly on a condition.
