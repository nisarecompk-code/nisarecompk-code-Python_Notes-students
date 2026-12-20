# 4. break and continue
break
break   immediately stops the loop.

    for i in range(1, 20):
        if i % 7 == 0:
                break

           print(i)


Output:










The loop stops when it reaches 7 , the first multiple of 7 .
continue
continue      skips the current repetition and moves to the next one.

    for i in range(1, 20):
        if i % 7 == 0:
                   continue

           print(i)


This prints the numbers from 1 to 19 , except multiples of 7 :





        break    stops the entire loop.
        continue   skips only the current repetition.
