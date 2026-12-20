# 3. Set
A set stores unique values and is written using curly brackets {} .

    numbers = {4, 5, 4, 5, 9}


    print(numbers)
    print(len(numbers))          # 3


Repeated values are automatically removed.
Sets are unordered, so their display order is not guaranteed. They also do not
support indexing:

    # print(numbers[0])          # Error


You can loop through a set:

    for value in numbers:
        print(value)





Elements can be added using add() :

    numbers.add(10)
    print(numbers)


An empty set must be created using set() :

    empty_set = set()


Writing {} creates an empty dictionary, not an empty set.
