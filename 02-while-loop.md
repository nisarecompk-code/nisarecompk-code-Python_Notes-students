# 2. while Loop
A while loop repeats a block of code while its condition is True .

    i = 1


    while i <= 5:
           print(i)
           i += 1


Output:





Updating the loop variable is important. Without i += 1 , the condition may
always remain true and create an infinite loop.

Increasing star pattern
    i = 1


    while i <= 5:
           print(i * "*")
           i += 1


Output:

   *
   **
   ***
   ****
   *****




Decreasing star pattern




    i = 5


    while i > 0:
           print(i * "*")
           i -= 1


Output:

   *****
   ****
   ***
   **
   *
