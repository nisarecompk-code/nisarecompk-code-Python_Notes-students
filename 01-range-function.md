# 1. range() Function
range()    generates a sequence of numbers, commonly used with loops.

    numbers = range(5)
    print(numbers)           # range(0, 5)


The general syntax is:

    range(start, stop, step)


      start   is included.
      stop    is excluded.
      step    controls the difference between numbers.
     The default start is 0 .
     The default step is 1 .

    range(5)                  # 0, 1, 2, 3, 4
    range(1, 6)               # 1, 2, 3, 4, 5
    range(2, 11, 2)           # 2, 4, 6, 8, 10
    range(5, 0, -1)           # 5, 4, 3, 2, 1


The stop value is not included in the sequence.
