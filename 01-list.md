# 1. List
A list stores multiple values in one variable. It is written using square brackets
[] .





    marks = [98, 97, 95, 93.5, "A"]


    print(marks)
    print(len(marks))          # 5


A list can contain values of different data types.

Indexing
List indexing starts from 0 . Negative indexing counts from the end.

    print(marks[0])           # 98
    print(marks[1])           # 97
    print(marks[-1])          # A
    print(marks[-2])          # 93.5


Slicing
Slicing extracts part of a list:

    print(marks[0:3])                # [98, 97, 95]
    print(marks[-3:-1])              # [95, 93.5]


The start position is included, while the end position is excluded.

Looping through a list
    for score in marks:
        print(score)


Adding elements
append()   adds an element at the end:

    marks.append(95)
    print(marks)


insert()   adds an element at a particular position:





    marks.insert(0, 100)
    print(marks)


The first argument is the position, and the second is the value.

Checking for an element
    print(95 in marks)        # True
    print(99 in marks)        # False


Clearing a list
    marks.clear()

    print(marks)             # []
    print(len(marks))        # 0


Lists are mutable, meaning their elements can be added, removed or changed.

    marks = [98, 97, 95]
    marks[0] = 100


    print(marks)      # [100, 97, 95]
