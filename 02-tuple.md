# 2. Tuple
A tuple stores multiple values and is written using parentheses () .

    marks = (98, 97, 95, 93, 95, 95)


    print(marks)


Tuples are immutable, so their elements cannot be changed:

    # marks[0] = 50       # Error





count()
count()   returns how many times a value occurs:

    print(marks.count(95))           # 3


index()
index()   returns the position of the first occurrence:

    print(marks.index(95))           # 2


Tuple indexing and looping work like lists:

    print(marks[0])

    for score in marks:
        print(score)
